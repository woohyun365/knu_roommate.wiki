# PR #53 Code Review: 공통 ModalShell 도입 및 ARIA semantics 정렬

> **PR**: `refactor/pr4-modal-shell-aria -> dev`
> **변경 파일**: 9개 (+108 / -25)
> **리뷰 일자**: 2026-03-05

## 개요

BottomSheet/Modal 계열에 스크롤 락, 포커스 트랩, ARIA 속성을 공통 적용하고 입력 필드 접근성 속성을 강화한 PR이다. 전체 방향은 좋고 적용 범위도 일관적이다.

다만 `ProfileMoreMenu`의 팝오버 semantics와 포커스 복원 처리에서 접근성/안정성 리스크가 남아 있다.

---

## 이슈 목록

### [MEDIUM] `ProfileMoreMenu` 트리거/팝오버 ARIA 의미가 불일치

**파일**: `apps/web/src/main/components/ProfileDetailSheet.tsx:113`, `apps/web/src/main/components/ProfileMoreMenu.tsx:61-64`

트리거는 `aria-haspopup="dialog"`로 선언되어 있는데, 실제 팝오버는 `role="dialog"`/`role="menu"`가 없다.

```tsx
aria-haspopup="dialog"
...
<div aria-label="프로필 메뉴" ...>
```

스크린리더 입장에서 “대화상자 열림” 기대와 실제 구조가 맞지 않아 탐색 일관성이 떨어질 수 있다.

---

### [LOW] `ProfileMoreMenu` 포커스 복원 대상 참조가 cleanup 시점 ref 변화에 취약

**파일**: `apps/web/src/main/components/ProfileMoreMenu.tsx:53-56`

cleanup에서 `triggerRef.current`를 직접 읽어 복원 대상을 결정한다.

```ts
const restoreTarget = triggerRef?.current ?? previousFocusRef.current;
restoreTarget?.focus();
```

cleanup 시점에 ref 대상이 바뀌거나 unmount되면 의도한 포커스 복원이 실패할 수 있다. 실제로 lint 경고(`react-hooks/exhaustive-deps`)가 발생한다.

---

### [LOW] 백드롭이 클릭 전용으로 남아 키보드 상호작용 semantic이 약함

**파일**:
- `apps/web/src/main/components/BuildingStatusSheet.tsx:85`
- `apps/web/src/main/components/DormitoryGuideSheet.tsx:62`

백드롭이 `div onClick`만 제공하고 있어, 포인터 외 상호작용에 대한 semantic이 부족하다. ESC 닫기가 있어 기능은 동작하지만 접근성 측면에서 보완 여지가 있다.

---

## 요약 테이블

| 심각도 | 항목 | 파일 |
|--------|------|------|
| MEDIUM | 팝오버 ARIA 의미 불일치 (`aria-haspopup="dialog"` vs role 부재) | `ProfileDetailSheet.tsx:113`, `ProfileMoreMenu.tsx:61-64` |
| LOW | 포커스 복원 대상 ref 변화 취약 | `ProfileMoreMenu.tsx:53-56` |
| LOW | 백드롭 keyboard semantic 약함 | `BuildingStatusSheet.tsx:85`, `DormitoryGuideSheet.tsx:62` |

## 권장 조치

- `ProfileMoreMenu` 패턴을 `menu` 또는 `dialog` 중 하나로 명확히 고정하고 trigger ARIA를 맞춤.
- 포커스 복원 대상은 effect 진입 시점에 캡처한 안정 참조를 cleanup에서 사용.
- 백드롭 상호작용 정책(포인터 전용/키보드 포함)을 공통 컴포넌트 레벨에서 명시.

