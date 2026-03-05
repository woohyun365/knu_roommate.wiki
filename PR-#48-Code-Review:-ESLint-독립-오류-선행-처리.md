# PR #48 Code Review: ESLint 독립 오류 선행 처리

> **PR**: `refactor/pr0-eslint-independent -> dev`
> **변경 파일**: 2개 (+7 / -5)
> **리뷰 일자**: 2026-03-05

## 개요

랜딩 헤더 로고 링크를 `<a>`에서 `next/link`로 교체했고, `LifestyleEditSheet`의 `draft` 동기화를 `useEffect` 기반에서 렌더 단계 조건 분기로 변경했다.

기능 변화는 작지만, `LifestyleEditSheet` 동기화 방식 변경은 동작 가정(시트가 열린 상태에서 `lifestyle` prop이 바뀌지 않음)에 의존한다.

---

## 이슈 목록

### [MEDIUM] 시트 열린 상태에서 `lifestyle` prop 변경 시 `draft` 미동기화 위험

**파일**: `apps/web/src/main/components/LifestyleEditSheet.tsx:39`

현재 로직은 `isOpen` 토글 변화에만 반응한다:

```ts
if (prevIsOpen !== isOpen) {
  setPrevIsOpen(isOpen);
  if (isOpen) {
    setDraft(lifestyle);
  }
}
```

기존 구현(`useEffect([isOpen, lifestyle])`)과 달리, 시트가 열린 상태에서 상위에서 `lifestyle`이 갱신되면 `draft`는 갱신되지 않는다.

현재 플로우에서는 빈도가 낮지만, 추후 API 동기화/외부 갱신 시 stale 데이터로 저장될 수 있다.

---

## 요약 테이블

| 심각도 | 항목 | 파일 |
|--------|------|------|
| MEDIUM | 열린 시트 상태에서 prop 변경 미동기화 위험 | `LifestyleEditSheet.tsx:39` |

## 권장 조치

- 동기화 기준을 `isOpen`뿐 아니라 실제 데이터 변경까지 포함하도록 명시(예: `lifestyle` 변경 감지 정책).
- 렌더 단계 setState 패턴을 유지할지/효과 훅 기반으로 되돌릴지 팀 규칙을 정해 일관성 유지.

