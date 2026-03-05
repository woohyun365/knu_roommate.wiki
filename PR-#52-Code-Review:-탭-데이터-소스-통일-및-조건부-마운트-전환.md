# PR #52 Code Review: 탭 데이터 소스 통일 및 조건부 마운트 전환

> **PR**: `refactor/pr5-tab-data-render -> dev`
> **변경 파일**: 2개 (+50 / -26)
> **리뷰 일자**: 2026-03-05

## 개요

`Main`에서 탭을 `hidden` 유지 방식에서 조건부 마운트로 전환하고, `RoommateListTab`의 일부 상태(`sort/filter/view`)를 상위로 올려 탭 전환 시 유지되도록 조정했다.

핵심 상태는 일부 보존됐지만, 기존 동작 대비 UX 회귀가 발생할 수 있는 로컬 상태가 남아 있다.

---

## 이슈 목록

### [MEDIUM] 룸메탭 배너 닫힘 상태가 탭 전환 시 초기화됨 (기존 동작 회귀)

**파일**: `apps/web/src/main/Main.tsx:312`, `apps/web/src/main/tabs/RoommateListTab.tsx:70`

`RoommateListTab`가 조건부 마운트로 바뀌면서 컴포넌트가 탭 전환마다 unmount된다. 그런데 배너 노출 상태는 로컬 state로 남아 있다.

```ts
const [showProfileBanner, setShowProfileBanner] = useState(true);
```

사용자가 X로 배너를 닫아도 탭을 벗어났다 돌아오면 다시 표시된다.

---

### [LOW] 리스트 확장 상태(`displayCount`)가 탭 전환 시 초기화됨

**파일**: `apps/web/src/main/Main.tsx:312`, `apps/web/src/main/tabs/RoommateListTab.tsx:68`

`displayCount`도 로컬 state라 탭을 다시 열면 기본값(20)으로 돌아간다.

```ts
const [displayCount, setDisplayCount] = useState(20);
```

---

### [LOW] 조건부 마운트 전환에 대한 상태 보존/초기화 시나리오 테스트 부재

**파일**: `apps/web/src/main/Main.tsx`, `apps/web/src/main/tabs/RoommateListTab.tsx`

탭 전략 변경은 회귀 영향도가 큰 편인데, 배너/필터/정렬/페이지네이션 상태 보존 규칙을 검증하는 테스트가 보이지 않는다.

---

## 요약 테이블

| 심각도 | 항목 | 파일 |
|--------|------|------|
| MEDIUM | 배너 닫힘 상태 탭 전환 시 초기화 | `Main.tsx:312`, `RoommateListTab.tsx:70` |
| LOW | `displayCount` 탭 전환 시 초기화 | `Main.tsx:312`, `RoommateListTab.tsx:68` |
| LOW | 탭 마운트 전략 전환 회귀 테스트 부재 | `Main.tsx`, `RoommateListTab.tsx` |

## 권장 조치

- UX적으로 유지해야 하는 상태(배너/페이지네이션)를 상위로 lift하거나 persistence 정책을 명시.
- “유지할 상태/초기화할 상태”를 문서화하고 테스트로 고정.

