# PR #25 Code Review: 프로필 완성도 넛지, 시즌 통계 및 건물 현황 상세

> **PR**: FE/enhance/profile-nudge -> dev
> **변경 파일**: 6개 (+328 / -30)
> **리뷰 일자**: 2026-03-04

## 개요

룸메 찾기 탭에 프로필 완성 유도 배너, 프로필 100% 달성 시 축하 토스트, 홈탭 건물 현황에 시즌 통계 추가, 건물 현황 클릭 시 상세 BottomSheet, 시즌 활성 여부를 하드코딩에서 날짜 기반 런타임 계산으로 전환, 비시즌 시 매칭 데이터 초기화 및 매칭 수락 시 실제 점수 계산이 포함됨.

전반적으로 잘 구성된 PR. 프로필 완성도 로직의 공유 유틸 추출, 커밋 단위 분리, 비시즌 상태 처리 등이 깔끔하게 이루어져 있음.

---

## 이슈 목록

### [CRITICAL] `isSeasonActive` — SSR/Hydration mismatch 위험

**파일**: `season.ts:10-16`, `Main.tsx:170`, `HomeTab.tsx:88`, `RoommateListTab.tsx:149`

`isSeasonActive`가 `new Date()`를 기반으로 계산하므로, 서버 렌더링 시점과 클라이언트 hydration 시점의 날짜가 다르면 결과가 달라질 수 있다:

```ts
export function isSeasonActive(season: Season): boolean {
  const today = new Date(); // 서버 시간 ≠ 클라이언트 시간
  today.setHours(0, 0, 0, 0);
  const start = new Date(season.matchingStart + 'T00:00:00');
  const end = new Date(season.matchingEnd + 'T23:59:59');
  return today >= start && today <= end;
}
```

특히 `Main.tsx:170-175`에서 `useState` 초기값으로 사용되고 있어, 서버/클라이언트 결과 불일치 시 hydration 에러가 발생한다:

```ts
const seasonActive = isSeasonActive(CURRENT_SEASON);
const [matchRequests, setMatchRequests] = useState<MatchRequest[]>(
  seasonActive ? MOCK_REQUESTS : [],
);
```

**제안**: 클라이언트 전용으로 실행하는 패턴 적용. `useState`에서는 안전한 기본값을 사용하고 `useEffect`에서 실제 계산.

```ts
const [seasonActive, setSeasonActive] = useState(false);
useEffect(() => {
  setSeasonActive(isSeasonActive(CURRENT_SEASON));
}, []);
```

또는 현재 mock 데이터 단계에서는 매칭 기간이 과거(1/20~2/12)로 고정되어 서버/클라이언트 모두 `false`를 반환하므로 실질적 문제가 당장 발생하지는 않지만, API 연동 시 반드시 수정 필요.

---

### [HIGH] `handleAcceptRequest` — `user.lifestyle` 의존성 누락

**파일**: `Main.tsx:208-244`

`useCallback` 의존성 배열에 `matchRequests`만 있고 `user.lifestyle`이 빠져 있다:

```ts
const handleAcceptRequest = useCallback(
  (requestId: string) => {
    ...
    matchScore: partnerProfile ? calcMatchScore(user.lifestyle, partnerProfile.lifestyle) : 0,
    //                                          ^^^^^^^^^^^^^^ 클로저 캡처
    ...
  },
  [matchRequests], // user.lifestyle 누락!
);
```

사용자가 생활패턴을 수정한 뒤 매칭을 수락하면, 이전(stale) lifestyle 기준으로 점수가 계산된다.

**수정**:

```ts
[matchRequests, user.lifestyle]
```

---

### [MEDIUM] `wasCompleteOnMount` ref — 비동기 로딩 전환 시 의도치 않은 토스트

**파일**: `Main.tsx:101-112`

```ts
const hasShownCompletionToast = useRef(false);
const wasCompleteOnMount = useRef(getProfileCompletion(user).isComplete);

useEffect(() => {
  if (hasShownCompletionToast.current) return;
  if (wasCompleteOnMount.current) return;
  const { isComplete } = getProfileCompletion(user);
  if (isComplete) {
    setToast('프로필이 완성되었어요! 🎉');
    hasShownCompletionToast.current = true;
  }
}, [user]);
```

`useRef`는 컴포넌트 최초 생성 시 한 번만 평가된다. 현재 mock 데이터에서 `user` 초기값은 optional 필드가 모두 `null`이므로 문제없지만, 향후 서버에서 완성된 프로필을 비동기 로딩하면:

1. `wasCompleteOnMount`가 `false`로 초기화됨 (로딩 전 빈 상태)
2. 서버 데이터 도착 → `user` 업데이트 → `isComplete === true`
3. 이미 완성된 프로필인데 축하 토스트가 표시됨

**제안**: API 연동 시 로딩 완료 플래그를 추가하거나, 초기 로딩과 사용자 수정을 구분하는 로직 도입 필요. 현 시점에서는 주석으로 의도를 남겨두면 충분.

```ts
// NOTE: mock 기준. API 연동 시 초기 로딩 완료 후 wasCompleteOnMount를 재평가해야 함
const wasCompleteOnMount = useRef(getProfileCompletion(user).isComplete);
```

---

### [MEDIUM] BuildingStatusSheet — 백드롭 스크롤 미방지 및 접근성 누락

**파일**: `BuildingStatusSheet.tsx:69-71`

```tsx
<div className="fixed inset-0 z-[60] flex items-end">
  <div className="absolute inset-0 bg-black/40" onClick={onClose} />
```

1. **body 스크롤 미방지**: 시트가 열려 있을 때 배경이 스크롤됨
2. **키보드 접근성 없음**: 백드롭 `div`에 `role`, `aria-label`, `onKeyDown` 없음
3. **ESC 닫기 미지원**: 키보드만으로 시트를 닫을 수 없음

`DormitoryGuideSheet`에서 동일 패턴을 따른 것으로 보이며, 프로젝트 전체 BottomSheet에 일괄 적용할 개선사항. 이 PR에서는 기존 패턴 준수로 문제 없으나 인지 필요.

**제안**: follow-up으로 공통 BottomSheet wrapper에 아래 항목 추가.

```ts
// ESC 닫기
useEffect(() => {
  const handler = (e: KeyboardEvent) => { if (e.key === 'Escape') onClose(); };
  document.addEventListener('keydown', handler);
  return () => document.removeEventListener('keydown', handler);
}, [onClose]);

// body 스크롤 방지
useEffect(() => {
  document.body.style.overflow = 'hidden';
  return () => { document.body.style.overflow = ''; };
}, []);
```

---

### [MEDIUM] `getTopValue` — 타입 안전성

**파일**: `BuildingStatusSheet.tsx:33-35`

```ts
const v = p.lifestyle[field];
return v !== null && targetValues.includes(v);
```

`LifestyleData`의 필드 타입이 `string | null`이므로 `targetValues.includes(v)`에서 `v`가 `string`으로 좁혀지는 것은 `v !== null && ...` 패턴 덕분이지만, `LifestyleData[field]`의 리턴 타입이 유니온 전체로 풀리면 엄격한 tsconfig에서 타입 에러가 날 수 있다.

**제안**: 명시적 타입 가드 추가.

```ts
const v = p.lifestyle[field];
if (v === null) return false;
return targetValues.includes(v);
```

---

### [LOW] Mock 데이터에 주석 누락

**파일**: `HomeTab.tsx:138-141`

```ts
const buildingActiveUsers = 47;
const seasonPopularCondition = '비흡연 + 24시 이전 취침';
const todayNewUsers = 3;
const buildingMatchableUsers = 35;
```

`season.ts`의 `CURRENT_SEASON`에는 `// Mock data (추후 API 연동)` 주석이 있지만, 이 변수들에는 없어 향후 API 교체 시 찾기 어려움.

**제안**:

```ts
// Mock data (추후 API 연동)
const buildingActiveUsers = 47;
```

---

### [LOW] 프로필 배너 상태가 탭 컴포넌트 로컬에 존재

**파일**: `RoommateListTab.tsx:60`

```ts
const [showProfileBanner, setShowProfileBanner] = useState(true);
```

현재 `Main.tsx`에서 CSS `hidden` 기반 탭 전환을 사용하므로 컴포넌트가 유지되어 문제없음. 그러나 향후 lazy rendering으로 전환하면 탭 이동마다 배너가 다시 표시됨.

**제안**: 더 견고하게 하려면 `Main.tsx` 레벨에서 `showProfileBanner` 상태를 관리하고 prop으로 전달하는 방안 검토. 현 시점에서는 low priority.

---

## 요약 테이블

| 심각도 | 항목 | 파일 |
|--------|------|------|
| CRITICAL | `isSeasonActive` SSR hydration mismatch 위험 | `season.ts` / `Main.tsx:170` |
| HIGH | `handleAcceptRequest` useCallback 의존성 누락 (`user.lifestyle`) | `Main.tsx:208-244` |
| MEDIUM | `wasCompleteOnMount` ref — 비동기 전환 시 의도치 않은 토스트 | `Main.tsx:101-112` |
| MEDIUM | BuildingStatusSheet 백드롭 스크롤/접근성 누락 | `BuildingStatusSheet.tsx:69-71` |
| MEDIUM | `getTopValue` 타입 안전성 | `BuildingStatusSheet.tsx:33-35` |
| LOW | Mock 데이터 주석 누락 | `HomeTab.tsx:138-141` |
| LOW | 프로필 배너 상태 로컬 관리 | `RoommateListTab.tsx:60` |

## 권장 조치

- **CRITICAL 1건 + HIGH 1건**: 머지 전 수정 권장 (HIGH는 의존성 배열에 1줄 추가로 해결 가능)
- **MEDIUM 3건**: 가능하면 이 PR에서 수정, 또는 즉시 follow-up
- **LOW 2건**: follow-up으로 충분
