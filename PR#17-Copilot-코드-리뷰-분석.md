# PR#17 Copilot 코드 리뷰 분석

## 개요

PR#17 (FE: 관심 목록(북마크) 기능 구현)에 대해 GitHub Copilot이 2개 코멘트를 작성했다.
각 코멘트의 유효성을 분석하고, 적용 여부와 해결 방안을 정리한다.

---

## 코멘트 분석

### #1. UNASSIGNED_ID가 truthy라서 DIFFERENT_BUILDING 오탐 가능

- **파일**: `RoommateListTab.tsx:133-138`
- **지적**: `getMatchButtonState`에 전달하는 `userDormitoryId`/`targetDormitoryId`가 `UNASSIGNED_ID('unassigned')`인 경우에도 truthy라서 `DIFFERENT_BUILDING`으로 판정될 수 있다. `null` 또는 `UNASSIGNED_ID`면 `null`로 정규화해서 전달하라
- **유효성**: 높음
- **판단**: 적용

**근거**: `UNASSIGNED_ID = 'unassigned'`는 문자열이므로 truthy다. `getMatchButtonState`의 조건:

```ts
if (userDormitoryId && targetDormitoryId && userDormitoryId !== targetDormitoryId)
```

유저가 미배정(`'unassigned'`)이고 상대가 `'dorm-A'`면, 둘 다 truthy + 값이 다르므로 `DIFFERENT_BUILDING`으로 판정된다. 현재는 `RoommateListTab`의 호출부에서 `isUnassigned ? undefined : btnState`로 우회하고 있어 실제 오탐은 발생하지 않지만, `getMatchButtonState`는 범용 유틸이므로 함수 내부에서 방어하는 것이 안전하다.

**해결**: `RoommateListTab.tsx`에서 `getButtonState` 호출 시 `UNASSIGNED_ID`를 `null`로 정규화하여 전달.

---

### #2. UNASSIGNED_ID 케이스 테스트 추가

- **파일**: `matchRequest.test.ts:119-122`
- **지적**: 미배정 테스트가 `null` 케이스만 커버한다. `userDormitoryId === UNASSIGNED_ID`(및 `targetDormitoryId === UNASSIGNED_ID`)에서도 `DIFFERENT_BUILDING`이 나오지 않는다는 테스트를 추가하라
- **유효성**: 높음
- **판단**: 적용

**근거**: #1의 정규화 수정에 대한 회귀 테스트가 필요하다. 현재 `null` 케이스만 커버하므로, `UNASSIGNED_ID` 문자열이 전달되었을 때의 동작을 검증하는 테스트를 추가하면 향후 정규화 로직이 실수로 제거되더라도 즉시 감지할 수 있다.

**해결**: `matchRequest.test.ts`에 `userDormitoryId: 'unassigned'` / `targetDormitoryId: 'unassigned'` 케이스 테스트 추가.

---

## 요약

| # | 파일 | 내용 | 유효성 | 조치 |
|---|------|------|--------|------|
| 1 | RoommateListTab.tsx | UNASSIGNED_ID truthy → 오탐 방지 정규화 | 높음 | **적용** — 호출부에서 null 정규화 |
| 2 | matchRequest.test.ts | UNASSIGNED_ID 케이스 테스트 누락 | 높음 | **적용** — 테스트 추가 |
