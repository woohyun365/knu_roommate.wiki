# PR#18 Copilot Agent 코드 리뷰 분석

## 개요

PR#18은 Copilot Agent가 PR#17(관심 목록/북마크)에 대해 자동 생성한 리팩토링 PR이다.
`copilot/review-code-for-bookmark-feature` 브랜치에서 7가지 변경을 제안했다.
각 변경의 유효성을 분석하고, 선별 적용 여부를 정리한다.

---

## 코멘트 분석

### #1. BookmarkToggleButton 컴포넌트 추출

- **파일**: `components/BookmarkToggleButton.tsx` (신규)
- **내용**: `UserCard`와 `ProfileDetailSheet`의 북마크 아이콘을 공유 컴포넌트로 추출. `size`/`stopPropagation`/`aria-pressed` props 지원
- **유효성**: 중간
- **판단**: 미적용

**근거**: 두 곳의 공통 부분은 아이콘 토글 + aria-label뿐이고, 컨테이너 스타일(크기, hover)과 이벤트 처리가 다르다. Copilot은 이 차이를 props로 분기하는데, 2곳에서만 쓰이고 각각 10줄 이하인 상황에서는 인라인이 더 읽기 쉽다. 3곳 이상에서 사용하게 되면 그때 추출해도 늦지 않다.

---

### #2. 세그먼트 탭 접근성 (tablist/tab/aria-selected)

- **파일**: `RoommateListTab.tsx`
- **내용**: 세그먼트 탭에 `role="tablist"` / `role="tab"` / `aria-selected` 추가
- **유효성**: 높음
- **판단**: 적용

**근거**: 세그먼트 탭은 실제 탭 패턴이므로 ARIA role이 시맨틱하게 올바르다. 변경이 작고 사이드이펙트 없음.

---

### #3. 북마크 버튼 터치 영역 확대 (w-6 → w-9)

- **파일**: `UserCard.tsx`
- **내용**: UserCard 내 북마크 버튼의 터치 영역을 `w-6 h-6` (24px)에서 `w-9 h-9` (36px)로 확대
- **유효성**: 낮음
- **판단**: 미적용

**근거**: 44px 최소 터치 타겟 가이드라인은 이상적이지만, UserCard 헤더는 밀도가 높은 리스트 아이템이다. `w-9 h-9`로 변경하면:
- 아바타(40px)와 거의 같은 크기의 터치 영역이 뱃지 옆에 생김
- `gap-1.5` (6px) 간격에서 뱃지와 시각적 불균형
- 카드 헤더 높이 증가로 전체 카드 밀도에 영향

`ProfileDetailSheet`은 이미 `w-9 h-9`로 시트 헤더에 충분한 공간이 있어 문제없다. UserCard만의 트레이드오프.

---

### #4. ProfileDetailSheet headerRight 빈 div 방지

- **파일**: `ProfileDetailSheet.tsx`
- **내용**: `onToggleBookmark`도 `showActions`도 없을 때 `headerRight`에 빈 `<div>`가 렌더되는 것을 `undefined`로 수정
- **유효성**: 높음
- **판단**: 적용

**근거**: 불필요한 빈 DOM 노드가 렌더되는 것을 방지. 엣지 케이스이지만 깔끔한 수정.

---

### #5. matchButtonStyle.ts switch fall-through

- **파일**: `utils/matchButtonStyle.ts`
- **내용**: 동일한 반환값을 가진 5개 케이스(`REJECTED_COOLDOWN`, `OFF_SEASON`, `DIFFERENT_BUILDING`, `SLOT_FULL`, `BLOCKED`)를 하나의 fall-through로 합침
- **유효성**: 높음
- **판단**: 적용

**근거**: 동일 로직의 중복 제거. 가독성과 유지보수성 향상, 동작 변경 없음.

---

### #6. PAGE_SIZE 상수 추출

- **파일**: `constants/ui.ts`, `RoommateListTab.tsx`
- **내용**: 매직 넘버 `20`을 `PAGE_SIZE` 상수로 추출
- **유효성**: 낮음
- **판단**: 미적용

**근거**: 2곳(초기값, 증가분)에서만 사용되고, `20`의 의미가 자명하다. 상수화가 나쁘지 않으나 현재 규모에서는 over-engineering.

---

### #7. matchRequest.ts 코멘트 번호 수정

- **파일**: `utils/matchRequest.ts`
- **내용**: `DIFFERENT_BUILDING` 삽입 후 중복되던 4번 코멘트를 순차적(1~9)으로 수정
- **유효성**: 높음
- **판단**: 적용

**근거**: 단순하고 정확한 수정. 코드 가독성 개선.

---

## 요약

| # | 변경 | 유효성 | 조치 |
|---|------|--------|------|
| 1 | BookmarkToggleButton 추출 | 중간 | **미적용** — 현재 규모에서 over-abstraction |
| 2 | 탭 접근성 (tablist/tab/aria-selected) | 높음 | **적용** |
| 3 | 터치 영역 확대 (w-6→w-9) | 낮음 | **미적용** — 카드 헤더 밀도 트레이드오프 |
| 4 | headerRight 빈 div 방지 | 높음 | **적용** |
| 5 | switch fall-through | 높음 | **적용** |
| 6 | PAGE_SIZE 상수 | 낮음 | **미적용** — over-engineering |
| 7 | 코멘트 번호 수정 | 높음 | **적용** |
