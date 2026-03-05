# PR #47 리뷰 결정: ESLint 독립 오류 선행 처리

- PR: `refactor/pr0-eslint-independent -> dev`
- 리뷰 소스: codex-review + 수동 코드 대조
- 결정일: 2026-03-05

---

## 리뷰 요약

| # | 심각도 | 항목 | 소스 | 판단 |
|---|--------|------|------|------|
| 1 | MEDIUM | 시트 열린 상태에서 lifestyle prop 변경 시 draft 미동기화 | codex | 무시 (심각도 하향) |

---

## 상세 분석

### #1. LifestyleEditSheet draft 미동기화 위험

- **파일**: `LifestyleEditSheet.tsx:39`
- **codex 지적**: 기존 `useEffect([isOpen, lifestyle])`에서 `prevIsOpen` 기반 렌더 단계 분기로 변경하면서, 시트가 열린 상태에서 외부 lifestyle 변경 시 draft가 갱신되지 않음
- **codex 심각도**: MEDIUM
- **유효성**: 동작 변경은 사실

**판단: 무시 (심각도 LOW로 하향)**

**근거**:
1. lifestyle은 이 시트의 `onSave` → `Main.tsx:handleLifestyleChange`로만 변경됨. 저장 시 시트가 닫히므로, 시트가 열린 상태에서 외부 변경이 발생하는 코드 경로가 없음
2. 편집 시트에서 외부 변경으로 사용자 draft를 덮어쓰는 것은 오히려 잘못된 동작 (사용자 입력 손실)
3. 기존 `useEffect` 패턴이 ESLint `set-state-in-effect` 오류의 원인이었으므로, 렌더 단계 패턴이 React 권장 방향에 부합
4. 추후 API 연동 시 시트 열린 상태에서 lifestyle이 외부 변경되는 경로가 생기면 그때 재검토

---

## 최종 결정

**Merge 승인 — 수정 없이 진행**

변경 2건(LandingHeader `<a>` → `<Link>`, LifestyleEditSheet effect 패턴) 모두 의도대로 동작하며, codex finding은 이론적 위험이지만 현재 코드에서 실현 경로가 없음.
