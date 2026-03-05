# ProfileMoreMenu ARIA 패턴 결정

- 일시: 2026-03-05
- 상태: 결정됨
- 관련 Finding: [O-10](https://github.com/woohyun365/knu_roommate/wiki/%EB%A6%AC%ED%8C%A9%ED%86%A0%EB%A7%81-%EC%A7%80%EC%A0%90-%EB%B6%84%EC%84%9D#high--%EB%8B%A8%EA%B8%B0-%EC%B2%98%EB%A6%AC-%ED%95%84%EC%9A%94) (B-P1-03, [Issue#35](https://github.com/woohyun365/knu_roommate/issues/35))

---

## 문제

`ProfileMoreMenu.tsx:26`에 `role="menu"`가 선언되어 있지만, WAI-ARIA menu 패턴에서 요구하는 키보드 동작(Arrow 이동, Escape 닫기, 포커스 복귀)이 구현되지 않았다.

보조기기 사용자는 `role="menu"`를 보고 Arrow 키로 항목을 탐색할 수 있다고 기대하지만, 실제로는 동작하지 않아 기대와 실제가 불일치한다.

---

## 검토한 옵션

### A. 정식 ARIA menu 패턴 완성

`role="menu"` + `role="menuitem"`을 유지하고, Arrow/Home/End 키 탐색, Escape 닫기, 트리거 포커스 복귀를 모두 구현한다.

**장점**
- WAI-ARIA 명세와 완전히 일치
- 복잡한 메뉴 구조 확장 시 기반이 됨

**단점**
- 현재 메뉴 항목이 2~3개(신고, 차단 등)로 매우 단순한 구조 대비 구현 비용이 높음
- roving tabindex 관리 등 부수 코드 증가

### B. action popover로 단순화 (role 제거)

`role="menu"`를 제거하고, `role="dialog"` 또는 일반 popover로 전환한다. 각 항목은 `button`으로 마크업하고, Escape 닫기 + 포커스 복귀만 구현한다.

**장점**
- 실제 동작과 시맨틱이 일치 (거짓 약속 제거)
- 구현이 단순하며 항목이 적은 구조에 적합
- Escape/포커스 복귀만 추가하면 접근성 기본 계약 충족

**단점**
- 향후 메뉴 항목이 많아질 경우 menu 패턴 재도입 필요

---

## 결정: B 채택 (action popover 단순화)

`role="menu"`를 제거하고 일반 popover + button 구조로 전환한다.

**이유**
- 현재 메뉴 항목 수가 2~3개로, 정식 menu 패턴의 Arrow 탐색이 실질적 이점을 주지 않음
- "거짓 시맨틱"을 제거하는 것이 접근성 관점에서 오히려 더 나은 경험
- Escape 닫기 + 트리거 포커스 복귀만 추가하면 실사용 시나리오를 충분히 커버

---

## 구현 방향

### 변경 대상

| 파일 | 변경 |
|------|------|
| `ProfileMoreMenu.tsx` | `role="menu"` 제거, `role="menuitem"` -> `button`, Escape 닫기 + 포커스 복귀 추가 |
| 관련 테스트 | Escape 닫기 동작 검증 추가 |
