# 관심목록 내 다른 건물 유저 매칭 요청 제한

- 일시: 2026-03-01
- 상태: 결정됨
- 선행 결정: [[UX: 관심목록 모드에서 기숙사 필터 적용 여부]]

---

## 문제

관심목록 모드에서 기숙사 필터를 해제하면서, 다른 건물 유저의 프로필이 노출된다.
현재 상태 머신(`getMatchButtonState`)에는 건물 비교 로직이 없으므로, 다른 건물 유저에게도 "매칭 요청" 버튼이 활성화된다.
같은 건물끼리만 매칭이 가능한 정책에 위배된다.

---

## 검토한 옵션

### A. 상태 머신에 `DIFFERENT_BUILDING` 상태 추가

기존 `getMatchButtonState`에 건물 비교 조건을 추가하고, 전용 버튼 스타일을 표시한다.

**변경 파일**

| 파일 | 변경 |
|------|------|
| `types/match.ts` | `MatchButtonState` 유니온에 `DIFFERENT_BUILDING` 추가 |
| `utils/matchRequest.ts` | `GetMatchButtonStateParams`에 `targetDormitoryId`, `userDormitoryId` 추가, 우선순위 2번(비시즌 다음)에 건물 비교 |
| `utils/matchButtonStyle.ts` | `DIFFERENT_BUILDING` 케이스 추가 (라벨: "다른 건물", 비활성) |
| `tabs/RoommateListTab.tsx` | `getMatchButtonState` 호출 시 건물 ID 전달 |

**우선순위 배치**: BLOCKED(1) → OFF_SEASON(2) → **DIFFERENT_BUILDING(3)** → MATCHED(4) → ...

- 차단/비시즌보다는 낮고, 매칭 상태보다는 높은 우선순위
- 이유: 차단된 유저는 건물 관계없이 차단, 비시즌이면 건물 비교 무의미. 반면 이미 매칭 중이라면 "매칭됨"보다 "다른 건물"이 표시되는 게 혼란스러우므로 매칭 상태가 우선

**장점**
- 기존 상태 머신 패턴과 일관성 유지
- 버튼 라벨로 사용자에게 이유를 명확히 전달
- `exhaustive switch`로 타입 안전성 보장

**단점**
- 4개 파일 수정 필요

### B. 렌더링 시점에서 `disabled` prop 확장

`RoommateListTab`에서 `disabled={isUnassigned || profile.dormitoryId !== user.dormitoryId}`로 처리한다.

**장점**
- 1개 파일 수정으로 간단

**단점**
- 버튼 텍스트가 "매칭 요청"인 채로 비활성 → 사용자에게 이유 전달 불가
- 상태 머신과 분리된 로직으로 관리 포인트 분산
- 미배정 유저의 disabled와 다른 건물의 disabled가 혼재

---

## 결정: A 채택

상태 머신에 `DIFFERENT_BUILDING` 상태를 추가한다.

**이유**
- 이미 8가지 상태를 discriminated union으로 관리하는 구조이므로, 9번째 상태를 추가하는 것이 자연스럽다.
- "다른 건물"이라는 명확한 라벨로 사용자에게 매칭 불가 이유를 전달할 수 있다.
- 타입 시스템이 새 상태의 핸들링 누락을 컴파일 타임에 잡아준다.

---

## 구현 상세

### 상태 우선순위 (변경 후)

```
1. BLOCKED         — 차단된 유저
2. OFF_SEASON      — 비시즌
3. DIFFERENT_BUILDING — 다른 건물 (신규)
4. MATCHED         — 이미 매칭 중
5. PENDING_SENT    — 보낸 요청 대기
6. PENDING_RECEIVED — 받은 요청 대기
7. REJECTED_COOLDOWN — 거절 쿨다운
8. SLOT_FULL       — 요청 한도 초과
9. REQUEST         — 매칭 요청 가능
```

### 버튼 스타일

- 라벨: `다른 건물`
- 스타일: `bg-gray-200 text-gray-500 cursor-not-allowed` (OFF_SEASON과 동일 톤)
- clickable: `false`
