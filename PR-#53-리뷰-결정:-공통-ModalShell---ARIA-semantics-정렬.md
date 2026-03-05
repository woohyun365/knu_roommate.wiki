# PR #53 리뷰 결정: 공통 ModalShell + ARIA semantics 정렬

- PR: `refactor/pr4-modal-shell-aria -> dev`
- 리뷰 소스: codex-review
- 결정일: 2026-03-05

---

## 리뷰 요약

| # | 심각도 | 항목 | 판단 |
|---|--------|------|------|
| 1 | MEDIUM | ProfileMoreMenu 트리거/팝오버 ARIA 의미 불일치 | 적용 |
| 2 | LOW | 포커스 복원 대상 ref 변화 취약 | 적용 |
| 3 | LOW | 백드롭 keyboard semantic 약함 | 무시 |

---

## 상세 분석

### #1. [MEDIUM] ProfileMoreMenu ARIA 의미 불일치

- **파일**: `ProfileDetailSheet.tsx:113`, `ProfileMoreMenu.tsx:61-64`
- **지적**: 트리거가 `aria-haspopup="dialog"`인데 팝오버에 `role="dialog"` 없음
- **유효성**: 유효 — SR 사용자가 "대화상자 열림" 기대와 실제 구조 불일치

**판단: 적용**

**해결**: 두 가지 옵션 중 선택
- **A (추천)**: `aria-haspopup="dialog"` 제거 → `aria-haspopup="true"` + `aria-expanded`만 유지. 팝오버는 role 없이 단순 action list로 유지
- **B**: 팝오버에 `role="dialog"` 추가 — 과잉일 수 있음 (2개 버튼짜리 메뉴에 dialog는 무거움)

### #2. [LOW] 포커스 복원 ref 변화 취약

- **파일**: `ProfileMoreMenu.tsx:53-56`
- **지적**: cleanup에서 `triggerRef.current`를 직접 읽으면 unmount 시 ref가 null일 수 있음
- **유효성**: 유효 — cleanup 시점에 ref 대상 변경 가능

**판단: 적용**

**해결**: effect 진입 시점에 ref를 로컬 변수로 캡처
```ts
useEffect(() => {
  const trigger = triggerRef?.current;
  return () => {
    const target = trigger ?? previousFocusRef.current;
    target?.focus();
  };
}, [...]);
```

### #3. [LOW] 백드롭 keyboard semantic 약함

- **파일**: `BuildingStatusSheet.tsx:85`, `DormitoryGuideSheet.tsx:62`
- **지적**: 백드롭이 `div onClick`만 제공, keyboard 상호작용 semantic 부족
- **유효성**: 유효하지만 영향도 극히 낮음

**판단: 무시**

**근거**: ESC 닫기가 이미 구현되어 있으므로 키보드 사용자의 닫기 경로는 확보됨. 백드롭은 포인터 전용이 일반적 관행이며, 접근성 표준에서도 ESC가 primary 닫기 수단.

---

## 최종 결정

**조건부 Merge — 2건 수정 후 승인**

| # | 수정 항목 | 규모 |
|---|----------|------|
| 1 | ProfileMoreMenu `aria-haspopup="dialog"` → `"true"` 변경 | S |
| 2 | 포커스 복원 ref를 effect 진입 시 로컬 캡처 | S |
