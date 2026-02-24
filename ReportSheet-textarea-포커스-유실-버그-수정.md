# ReportSheet textarea 포커스 유실 버그

## 증상

프로필 상세 → 더보기(···) → 신고하기 → ReportSheet의 "상세 내용" textarea에 글자를 **한 글자 입력하면 즉시 포커스가 풀림**. 연속 입력이 불가능한 상태.

## 환경

- `ProfileDetailSheet` → `BaseBottomSheet` (외부)
- `ReportSheet` → `BaseBottomSheet` (내부, 외부의 children으로 렌더)
- `ConfirmDialog` → 자체 `useFocusTrap` (마찬가지로 외부 children)

## 원인 분석

### 1단계: 컴포넌트 구조 확인

```
<BaseBottomSheet>              ← useFocusTrap(isOpen=true, onClose=handleClose)
  <div>프로필 콘텐츠</div>
  <ProfileMoreMenu />
  <ConfirmDialog />            ← useFocusTrap(isOpen, onClose)
  <ReportSheet>                ← 내부적으로 BaseBottomSheet 사용
    <BaseBottomSheet>          ← useFocusTrap(isOpen=true, onClose)
      <textarea />
    </BaseBottomSheet>
  </ReportSheet>
</BaseBottomSheet>
```

ReportSheet가 열리면 **외부 BaseBottomSheet의 focus trap**과 **ReportSheet 내부 BaseBottomSheet의 focus trap**이 **동시에 활성화**된다.

### 2단계: useFocusTrap effect 의존성 문제

```ts
// hooks/useFocusTrap.ts
useEffect(() => {
  if (!isOpen) return;
  const timer = setTimeout(() => {
    containerRef.current?.focus();   // ← 컨테이너에 강제 포커스
  }, 0);
  // ...
}, [isOpen, onClose]);               // ← onClose가 dependency에 포함
```

`ProfileDetailSheet`의 `handleClose`는 **매 렌더마다 새로운 함수 참조**를 생성한다:

```ts
// ProfileDetailSheet.tsx
const handleClose = () => {    // ← 렌더마다 새 참조
  setShowMoreMenu(false);
  onClose();
};
```

### 3단계: 버그 발생 흐름

```
사용자가 textarea에 'ㅎ' 입력
  → ReportSheet 내부 setDetail('ㅎ') 호출
  → ReportSheet 리렌더
  → ProfileDetailSheet 리렌더 (부모)
  → handleClose 새 참조 생성
  → 외부 BaseBottomSheet 리렌더 (onClose prop 변경)
  → useFocusTrap의 [isOpen, onClose] 의존성 변경 감지
  → effect cleanup 실행 (previousFocusRef.current?.focus())
  → effect 재실행 → setTimeout(() => containerRef.current?.focus(), 0)
  → 외부 BaseBottomSheet 컨테이너에 포커스 강제 이동
  → textarea 포커스 유실
```

## 근본 원인 (2가지)

| # | 원인 | 위치 |
|---|------|------|
| 1 | `useFocusTrap`의 effect가 `onClose` 참조 변경에 불필요하게 재실행됨 | `hooks/useFocusTrap.ts` |
| 2 | 오버레이 컴포넌트(ReportSheet, ConfirmDialog)가 외부 BaseBottomSheet의 children 내부에 렌더되어 중첩 focus trap 발생 | `ProfileDetailSheet.tsx` |

## 해결

### Fix 1: useFocusTrap — onClose를 ref로 안정화

`onClose`를 ref에 저장하고, effect 의존성에서 제거한다. effect는 `isOpen` 변경 시에만 실행된다.

```ts
// Before
useEffect(() => { ... }, [isOpen, onClose]);

// After
const onCloseRef = useRef(onClose);
useEffect(() => { onCloseRef.current = onClose; });
useEffect(() => { ... onCloseRef.current() ... }, [isOpen]);
```

### Fix 2: ProfileDetailSheet — 오버레이를 BaseBottomSheet 바깥으로 이동

ReportSheet와 ConfirmDialog는 자체 overlay를 생성하는 독립 컴포넌트이므로, 외부 BaseBottomSheet의 children일 필요가 없다. Fragment로 감싸서 형제로 렌더한다.

```tsx
// Before
<BaseBottomSheet>
  <div>콘텐츠</div>
  <ConfirmDialog />
  <ReportSheet />
</BaseBottomSheet>

// After
<>
  <BaseBottomSheet>
    <div>콘텐츠</div>
    <ProfileMoreMenu />   ← absolute 위치이므로 내부 유지
  </BaseBottomSheet>
  <ConfirmDialog />        ← 자체 overlay, 바깥으로 이동
  <ReportSheet />          ← 자체 overlay, 바깥으로 이동
</>
```

### 적용 후 효과

- focus trap이 한 번에 하나만 활성 → 포커스 충돌 제거
- `onClose` 참조 변경이 effect를 재실행하지 않음 → 불필요한 포커스 강탈 방지
- 기존 접근성(Escape 닫기, Tab 순환) 동작 유지
