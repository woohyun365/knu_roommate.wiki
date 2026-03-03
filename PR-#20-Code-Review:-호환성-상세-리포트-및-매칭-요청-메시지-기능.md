# PR #20 Code Review: 호환성 상세 리포트 및 매칭 요청 메시지 기능

> **PR**: FE/feat/match-detail -> dev
> **변경 파일**: 7개 (+431 / -17)
> **리뷰 일자**: 2026-03-03

## 개요

프로필 상세에서 나와 상대의 생활패턴을 항목별로 비교하는 호환성 리포트, 매칭 요청 시 한마디 메시지를 첨부할 수 있는 전용 다이얼로그, 홈탭 매칭 카드 클릭 시 프로필 상세 연동 등이 추가됨.

전반적으로 깔끔하게 구현됨. 컴포넌트 분리, 접근성(focus trap, aria, keyboard) 처리, 기존 패턴 준수 등이 잘 되어 있음.

---

## 이슈 목록

### [HIGH] 점수 판정 로직/상수 중복 — 동기화 위험

**파일**: `CompatibilityReport.tsx` / `matchScore.ts`

`CompatibilityReport.tsx`와 `matchScore.ts`에 동일한 상수/함수가 중복 정의되어 있다:

- `BEDTIME_ORDER`, `WAKE_ORDER`, `NOISE_ORDER`, `CLEAN_ORDER`
- `indexDistance()`
- `POINTS_PER_FIELD` (CompatibilityReport에서는 선언만 하고 **사용하지 않음** — dead code)

향후 점수 체계가 변경될 때 한쪽만 수정하면 "점수는 75%인데 상세에서는 6/8 일치"처럼 불일치가 발생한다.

**제안**: `matchScore.ts`에서 `getFieldMatchLevel`과 순서 상수를 export하여 `CompatibilityReport`에서 import하거나, 공유 모듈로 추출.

```ts
// matchScore.ts에 추가
export { BEDTIME_ORDER, WAKE_ORDER, NOISE_ORDER, CLEAN_ORDER, indexDistance };
```

---

### [MEDIUM] null 값이 "일치"로 표시됨 — UX 오해 소지

**파일**: `CompatibilityReport.tsx:45`

```ts
if (mine === null || theirs === null) return 'match';
```

한쪽이 미입력이면 초록색 체크로 표시된다. 점수 계산에서 null을 만점 처리하는 것과 일관성은 있지만, 사용자 입장에서는 **실제로 비교한 결과가 아닌데 "일치"라고 보이는 것**이 혼란스럽다.

**제안**: `'unknown'` 같은 별도 레벨을 추가하여 "미입력" 항목은 회색 계열로 구분 표시.

```ts
type MatchLevel = 'match' | 'similar' | 'mismatch' | 'unknown';

// getFieldMatchLevel 내부
if (mine === null || theirs === null) return 'unknown';
```

---

### [MEDIUM] `handleConfirmAction`에서 `confirmAction` 초기화 누락

**파일**: `HomeTab.tsx:195-209`

```ts
const handleConfirmAction = () => {
  if (!confirmAction) return;
  switch (confirmAction.type) {
    case 'cancel':
      onCancelRequest?.(confirmAction.requestId);
      break;
    case 'reject':
      onRejectRequest?.(confirmAction.requestId);
      break;
    case 'accept':
      onAcceptRequest?.(confirmAction.requestId);
      break;
  }
  setSelectedRequest(null);  // 프로필 시트 닫기
  // setConfirmAction(null) 호출 없음!
};
```

현재는 `ConfirmDialog`가 내부에서 `onConfirm()` 후 `onClose()`를 호출하므로(`ConfirmDialog.tsx:63-64`) 결과적으로 `setConfirmAction(null)`이 실행되어 **동작은 정상**이다. 하지만 이것은 `ConfirmDialog`의 내부 구현에 의존하는 암묵적 계약이다.

**제안**: `handleConfirmAction` 끝에 `setConfirmAction(null)`을 명시적으로 추가하여, ConfirmDialog 구현이 변경되어도 안전하게 동작하도록.

```ts
const handleConfirmAction = () => {
  if (!confirmAction) return;
  switch (confirmAction.type) { /* ... */ }
  setSelectedRequest(null);
  setConfirmAction(null);  // 명시적으로 다이얼로그 닫기
};
```

---

### [LOW] 주석 부정확

**파일**: `CompatibilityReport.tsx:48-51`

```ts
// indoorEating: OK counts as match
if (field === 'indoorEating' || field === 'smoker') {
```

주석은 `indoorEating`만 언급하지만 실제로는 `smoker`에도 동일 로직이 적용된다.

**수정안**:
```ts
// indoorEating, smoker: OK counts as match
```

---

### [LOW] `CONFIRM_CONFIG` / `CONFIRM_MESSAGE`가 컴포넌트 내부에 정의

**파일**: `HomeTab.tsx:211-220`

이 상수들은 props/state에 의존하지 않으므로 렌더마다 재생성된다. 컴포넌트 외부로 이동하면 불필요한 객체 생성을 방지할 수 있다.

---

### [LOW] partnerId 추출 로직 반복

**파일**: `HomeTab.tsx`

동일한 패턴이 3곳에 반복된다:

| 위치 | 함수 |
|------|------|
| `getPartnerProfile` (line 147) | `request.fromUserId === 'me' ? request.toUserId : request.fromUserId` |
| `selectedProfile` memo (line 171-173) | 동일 |
| `getPartnerNickname` (line 191) | 동일 |

**제안**: `getPartnerId(request: MatchRequest): string` 헬퍼로 추출.

```ts
const getPartnerId = (request: MatchRequest) =>
  request.fromUserId === 'me' ? request.toUserId : request.fromUserId;
```

---

### [LOW] `onRequestMatch={() => {}}` — 매 렌더마다 새 참조 생성

**파일**: `HomeTab.tsx:655`

no-op 함수를 인라인으로 전달하여 매 렌더마다 새 함수 참조가 생성된다. `ProfileDetailSheet`이 memo되어 있다면 불필요한 리렌더를 유발할 수 있다.

**제안**: 컴포넌트 외부에 `const noop = () => {};` 상수로 정의하거나, `hideMatchButton`이 true일 때 `onRequestMatch`를 optional로 처리하여 아예 전달하지 않는 방안.

---

## 요약 테이블

| 심각도 | 항목 | 파일 |
|--------|------|------|
| HIGH | 점수 판정 로직/상수 중복 (동기화 위험 + dead code) | `CompatibilityReport.tsx` / `matchScore.ts` |
| MEDIUM | null -> "일치" 표시 UX 혼란 | `CompatibilityReport.tsx:45` |
| MEDIUM | `handleConfirmAction`에서 암묵적 다이얼로그 닫기 의존 | `HomeTab.tsx:195-209` |
| LOW | 주석 부정확 (smoker 누락) | `CompatibilityReport.tsx:48` |
| LOW | 상수 객체 컴포넌트 내부 정의 | `HomeTab.tsx:211-220` |
| LOW | partnerId 추출 로직 3회 반복 | `HomeTab.tsx` |
| LOW | noop 함수 인라인 생성 | `HomeTab.tsx:655` |

## 권장 조치

- **HIGH 1건**: 리팩터링 시점에 반드시 해결 권장
- **MEDIUM 2건**: 가능하면 이 PR에서 수정
- **LOW 4건**: follow-up으로 충분
