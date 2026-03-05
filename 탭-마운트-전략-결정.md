# 탭 마운트 전략 결정

- 일시: 2026-03-05
- 상태: 결정됨
- 관련 Finding: [O-07](https://github.com/woohyun365/knu_roommate/wiki/%EB%A6%AC%ED%8C%A9%ED%86%A0%EB%A7%81-%EC%A7%80%EC%A0%90-%EB%B6%84%EC%84%9D#high--%EB%8B%A8%EA%B8%B0-%EC%B2%98%EB%A6%AC-%ED%95%84%EC%9A%94) (B-P1-05, [Issue#37](https://github.com/woohyun365/knu_roommate/issues/37))

---

## 문제

`Main.tsx:291`에서 4개 탭을 CSS `hidden`으로 상시 마운트하여 탭 전환 시 상태를 보존하고 있다. 이로 인해 한 탭의 상태 변경(북마크 토글, 매칭 액션 등)이 모든 탭의 리렌더를 유발하여 성능이 저하된다.

```tsx
<div className={activeTab !== 'home' ? 'hidden' : undefined}>
  <HomeTab ... />
</div>
<div className={activeTab !== 'list' ? 'hidden' : undefined}>
  <RoommateListTab ... />
</div>
```

---

## 검토한 옵션

### A. 상시 마운트 유지 + selector 기반 구독 최적화

현재 구조를 유지하되, 각 탭이 필요한 상태만 구독하도록 `useMemo`/`React.memo`/context selector로 리렌더 범위를 제한한다.

**장점**
- 탭 전환 시 DOM 재생성 없이 즉시 전환 (상태 보존 완전 보장)
- 스크롤 위치, 입력 중인 폼 상태 등이 자연스럽게 유지됨

**단점**
- 4개 탭의 전체 DOM이 항상 메모리에 존재
- 최적화가 충분히 적용되지 않으면 여전히 불필요한 리렌더 발생

### B. 조건부 마운트 + 상태 캐시

활성 탭만 마운트하고, 비활성 탭의 상태(스크롤 위치, 필터 등)를 ref나 외부 store에 캐시한다.

**장점**
- 비활성 탭의 렌더/메모리 비용 완전 제거
- 상태 변경이 활성 탭에만 영향

**단점**
- 탭 전환마다 DOM 재생성 비용 발생
- 캐시해야 할 상태를 명시적으로 관리해야 함 (스크롤, 필터 등)
- 탭 복귀 시 잠깐의 로딩/레이아웃 시프트 가능

### C. 조건부 마운트 + 상태 끌어올리기 (현실적 절충안)

활성 탭만 렌더하되, 탭 간 공유 상태(bookmarks, matchRequests 등)는 이미 `Main.tsx`에서 관리하므로 추가 캐시 없이도 대부분 보존된다. 탭 로컬 상태(스크롤, 정렬 등)만 최소한으로 캐시한다.

**장점**
- 리렌더 범위를 활성 탭으로 완전히 격리
- 현재 구조에서 대부분의 상태가 이미 부모에 있으므로 캐시 대상이 적음
- 구현이 B보다 단순

**단점**
- 탭 복귀 시 마운트 비용 (실측 필요)

---

## 결정: C 채택 (조건부 마운트 + 상태 끌어올리기)

활성 탭만 렌더하는 조건부 마운트로 전환한다.

**이유**
- 현재 코드 분석 결과, 탭 간 공유 상태(user, matchRequests, bookmarkedUserIds, blockedUsers 등)는 이미 `Main.tsx`에서 관리 중
- 탭 로컬 상태 중 보존이 필요한 것은 `RoommateListTab`의 정렬/필터/스크롤 정도
- 4개 탭 전체 DOM 상시 유지보다 활성 탭 1개만 렌더하는 것이 성능상 명확히 유리
- 항목 수가 많은 `RoommateListTab`의 경우 마운트 비용보다 상시 리렌더 비용이 더 큼

---

## 구현 방향

### 변경 전

```tsx
<div className={activeTab !== 'home' ? 'hidden' : undefined}>
  <HomeTab ... />
</div>
```

### 변경 후

```tsx
{activeTab === 'home' && <HomeTab ... />}
{activeTab === 'list' && <RoommateListTab ... />}
```

### 탭 로컬 상태 캐시 대상

| 탭 | 캐시 대상 | 방법 |
|----|----------|------|
| RoommateListTab | 정렬 기준, 필터 상태 | `Main.tsx`로 끌어올리기 |
| HomeTab | requestTab ('sent'/'received') | `Main.tsx`로 끌어올리기 또는 초기화 허용 |
| ProfileTab, SettingsTab | 없음 | 재마운트 허용 |

### 변경 대상

| 파일 | 변경 |
|------|------|
| `Main.tsx` | CSS hidden -> 조건부 렌더, 필요한 탭 로컬 상태 끌어올리기 |
| `RoommateListTab.tsx` | 정렬/필터 상태를 props로 받도록 변경 |
