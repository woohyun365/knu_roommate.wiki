# PR#12 Copilot 코드 리뷰 분석

## 개요

PR#12 (FE: 신고/차단 기능 구현)에 대해 GitHub Copilot이 6개 코멘트를 작성했다.
각 코멘트의 유효성을 분석하고, 적용 여부와 해결 방안을 정리한다.

---

## 코멘트 분석

### #1. ProfileMoreMenu — 하드코딩된 위치 (`right-14`)

- **파일**: `main/components/ProfileMoreMenu.tsx:35`
- **지적**: `right-14` 오프셋이 헤더 레이아웃 변경 시 깨질 수 있으니 Portal/동적 위치를 고려하라
- **유효성**: 낮음
- **판단**: 무시

**근거**: 이 메뉴는 `BaseBottomSheet` 헤더 내부에서 `absolute` 포지셔닝으로 동작한다. 헤더 구조가 `headerRight`(더보기 버튼) → 닫기 버튼(w-9)으로 고정되어 있으며, `right-14`는 이 레이아웃에 정확히 맞는 값이다. 헤더 구조가 변경될 가능성이 현재로서는 없고, Portal + 동적 위치 계산은 이 단순한 드롭다운에 과잉 엔지니어링이다.

---

### #2. handleUnblockUser — `setTimeout(0)` 토스트 패턴

- **파일**: `main/Main.tsx:109-122`
- **지적**: `setTimeout(0)`은 race condition 가능성이 있으니 동기적으로 처리하거나 닉네임을 파라미터로 받아라
- **유효성**: 높음
- **판단**: 적용

**근거**: `setBlockedUsers` updater 함수 내부에서 `setToast`를 호출하기 위해 `setTimeout(0)`을 사용한 것은 workaround다. Copilot의 제안(외부에서 `blockedUsers`를 조회) 방식은 `useCallback`에 `blockedUsers` 의존성이 추가되어 안정성이 떨어진다. 대신 **닉네임을 파라미터로 받는 방식**이 가장 깔끔하다.

**해결**:
```ts
// Before: setTimeout workaround
const handleUnblockUser = useCallback((userId: string) => {
  setBlockedUsers((prev) => {
    const user = prev.find((u) => u.userId === userId);
    if (user) {
      setTimeout(() => setToast(`${user.nickname}님의 차단을 해제했어요`), 0);
    }
    return prev.filter((u) => u.userId !== userId);
  });
  // ...
}, []);

// After: 닉네임을 파라미터로 받아 동기적 처리
const handleUnblockUser = useCallback((userId: string, nickname: string) => {
  setToast(`${nickname}님의 차단을 해제했어요`);
  setBlockedUsers((prev) => prev.filter((u) => u.userId !== userId));
  // ...
}, []);
```

호출측(`BlockManageSheet`)에서 닉네임을 함께 전달하도록 수정 필요.

---

### #3. useFocusTrap — `useEffect` 의존성 배열 누락

- **파일**: `hooks/useFocusTrap.ts:13`
- **지적**: `onCloseRef` 갱신 effect에 `[onClose]` 의존성을 추가하라
- **유효성**: 낮음
- **판단**: 무시

**근거**: 의존성 배열 생략은 **의도적**이다. 이 패턴은 "매 렌더마다 ref를 최신 값으로 동기화"하는 관용적 표현으로, React 공식 문서에서도 동일 패턴을 사용한다. `[onClose]`를 넣으면 의미적으로 동일하긴 하지만, "매 렌더 실행"이라는 의도가 불명확해진다. `exhaustive-deps` ESLint 규칙도 ref 갱신 effect에는 보통 경고하지 않는다.

---

### #4. ReportSheet — handleClose/handleSubmit 상태 초기화 중복

- **파일**: `main/components/ReportSheet.tsx:20-31`
- **지적**: `handleClose`와 `handleSubmit` 모두 state를 초기화하므로 중복이다
- **유효성**: 낮음
- **판단**: 무시

**근거**: `handleClose`는 X 버튼/배경 클릭 경로, `handleSubmit`은 제출 버튼 경로에서 호출된다. 두 경로가 독립적이므로 각각 초기화하는 것이 맞다. 제출 후에는 부모의 `onSubmit` 콜백이 `setShowReportSheet(false)`로 시트를 닫으므로, `handleClose`가 다시 호출되지 않는다. 즉 실제로 중복 실행되지 않으며, 각 경로에서 자체적으로 cleanup하는 것이 방어적 프로그래밍으로 적절하다.

---

### #5. ProfileMoreMenu — ARIA 속성 부족

- **파일**: `main/components/ProfileMoreMenu.tsx:32-58`
- **지적**: `role="menu"`, `role="menuitem"`, `aria-expanded` 등을 추가하라
- **유효성**: 중간
- **판단**: 적용

**근거**: 프로젝트 내 다른 오버레이 컴포넌트들이 ARIA를 적용하고 있다 (`BaseBottomSheet`의 `role="dialog"`, `ConfirmDialog`의 `role="alertdialog"`). 일관성을 위해 메뉴에도 WAI-ARIA menu 패턴을 적용한다.

**해결**:
```tsx
// 메뉴 컨테이너에 role="menu", aria-label 추가
<div ref={menuRef} role="menu" aria-label="프로필 메뉴" ...>
  // 각 항목에 role="menuitem" 추가
  <button role="menuitem" ...>차단하기</button>
  <button role="menuitem" ...>신고하기</button>
</div>
```

트리거 버튼(`ProfileDetailSheet`의 `···` 버튼)에 `aria-haspopup="menu"`, `aria-expanded` 추가.

---

### #6. Main.tsx — `blockedUsers`와 `blockedUserIds` 이중 상태

- **파일**: `main/Main.tsx:92-94`
- **지적**: 동기화 위험이 있으니 `useMemo`로 `blockedUserIds`를 파생시키라
- **유효성**: 높음
- **판단**: 적용

**근거**: `blockedUserIds`를 별도 `useState`로 관리하면 두 상태가 불일치할 위험이 있다. `blockedUsers` 배열에서 `useMemo`로 Set을 파생시키면 단일 소스(single source of truth)로 관리되어 동기화 버그가 원천 차단된다. 차단 목록이 수천 명이 될 가능성이 없으므로 성능 문제도 없다.

**해결**:
```ts
// Before: 이중 상태
const [blockedUsers, setBlockedUsers] = useState<BlockedUser[]>([]);
const [blockedUserIds, setBlockedUserIds] = useState<Set<string>>(new Set());

// After: useMemo로 파생
const [blockedUsers, setBlockedUsers] = useState<BlockedUser[]>([]);
const blockedUserIds = useMemo(
  () => new Set(blockedUsers.map((u) => u.userId)),
  [blockedUsers],
);
```

`handleBlockUser`, `handleUnblockUser`에서 `setBlockedUserIds` 호출 제거.

---

## 요약

| # | 파일 | 내용 | 유효성 | 조치 |
|---|------|------|--------|------|
| 1 | ProfileMoreMenu | `right-14` 하드코딩 | 낮음 | 무시 |
| 2 | Main.tsx | `setTimeout(0)` 토스트 | 높음 | **적용** |
| 3 | useFocusTrap | effect 의존성 배열 | 낮음 | 무시 |
| 4 | ReportSheet | state 초기화 중복 | 낮음 | 무시 |
| 5 | ProfileMoreMenu | ARIA 속성 부족 | 중간 | **적용** |
| 6 | Main.tsx | `blockedUserIds` 이중 상태 | 높음 | **적용** |
