# PR #48 리뷰 결정: 세션 가드 + 만료 fail-close

- PR: `refactor/pr1-session-guard-expiry -> dev`
- 리뷰 소스: codex-review + security-reviewer 에이전트
- 결정일: 2026-03-05

---

## 리뷰 요약

| # | 심각도 | 항목 | 소스 | 판단 |
|---|--------|------|------|------|
| 1 | CRITICAL | 세션 쿠키 발급 경로 부재 → /main 접근 불가 | codex + security | 적용 (merge 조건부) |
| 2 | HIGH | 쿠키 존재만 확인, 위조 쿠키 허용 | codex(MEDIUM) + security(HIGH) | 연기 (BE 연동 시) |
| 3 | LOW | fail-close 신규 분기 테스트 부재 | codex + security | 적용 |
| 4 | HIGH | Login.tsx 하드코딩 자격증명 잔존 | security 추가 발견 | 해당 없음 (PR #49 범위) |
| 5 | MEDIUM | secure cookie 속성 계획 부재 | security 추가 발견 | 연기 (BE 연동 시) |

---

## 상세 분석

### #1. [CRITICAL] 세션 쿠키 발급 경로 부재

- **파일**: `middleware.ts:5`, `Login.tsx:51`
- **지적**: middleware가 `auth-token` 쿠키를 확인하지만, 로그인 시 쿠키를 설정하는 코드가 없어 /main 진입 차단
- **유효성**: 유효

**판단: 적용 — PR #49와 merge 순서 연계 필수**

**근거**:
1. PR #48 단독 merge 시 모든 사용자의 /main 접근이 차단됨 (100% DoS)
2. 그러나 PR #49가 Login.tsx를 `authApi.login()` 기반으로 전환하므로, 기존 하드코딩 로그인도 동작하지 않음
3. 두 PR 모두 BE 미존재 상태의 스캐폴딩이므로, "인증 플로우 전체가 미완성"은 의도된 상태

**해결 방안**:
- **옵션 A**: PR #48의 middleware에 개발 환경 바이패스 추가 (`NODE_ENV === 'development'`일 때 가드 비활성)
- **옵션 B**: PR #49의 mock API에서 로그인 성공 시 쿠키 설정 코드 추가
- **옵션 C**: 두 PR을 동시에 merge하되, 현재 상태를 "BE 연동 전 스캐폴딩"으로 명시

**추천: 옵션 A** — middleware에 개발 바이패스를 추가하면 PR 독립성 유지 + 개발 중 접근 가능

### #2. [HIGH] 쿠키 존재만 확인 (토큰 검증 없음)

- **파일**: `middleware.ts:5-10`
- **codex 심각도**: MEDIUM → **security-reviewer**: HIGH (프로덕션 기준)
- **유효성**: 유효

**판단: 연기 — BE 연동 시 JWT 검증으로 교체**

**근거**:
1. 현재 BE API가 없으므로 검증할 토큰 구조 자체가 미정
2. 이 PR의 목적은 "가드 구조 도입"이지 "완전한 인증 구현"이 아님
3. BE 연동 PR에서 JWT 검증(jose/jwtVerify)으로 교체하는 것이 자연스러움
4. 교체 시점까지 TODO 주석으로 명시

### #3. [LOW] fail-close 신규 분기 테스트 부재

- **파일**: `matchRequest.ts:15-19`, `matchRequest.test.ts`
- **유효성**: 부분 유효 (빈 값/invalid date 분기 미커버)

**판단: 적용 — 테스트 추가**

**근거**:
1. fail-close는 보안 방어 로직이므로 회귀 방지 테스트 필수
2. 추가할 테스트 케이스: `expiresAt: ""`, `expiresAt: "invalid"`, `expiresAt: null/undefined`
3. PR 8(테스트 인프라)에서 처리 가능하지만, 보안 관련이므로 이 PR에서 바로 처리가 바람직

### #4. [HIGH] 하드코딩 자격증명 잔존 (security 추가 발견)

**판단: 해당 없음 — PR #49 범위**

Login.tsx의 하드코딩 자격증명은 PR #49에서 제거되는 대상. PR #48의 변경 범위가 아님.

### #5. [MEDIUM] secure cookie 속성 계획 부재 (security 추가 발견)

**판단: 연기 — BE 연동 시 함께 처리**

쿠키 발급 코드가 아직 없으므로, 발급 구현 시 HttpOnly/Secure/SameSite 속성을 강제하는 것으로 충분.

---

## 최종 결정

**조건부 Merge — 아래 2건 수정 후 승인**

1. middleware에 개발 환경 바이패스 추가 (또는 PR #49와 동시 merge 전략 확정)
2. fail-close 분기 테스트 추가 (빈 값, invalid date 케이스)

### 연기 항목 (BE 연동 시 처리)

Epic #44의 "BE 연동 보안 요구사항" 체크리스트에서 추적.

| 항목 | 처리 시점 |
|------|----------|
| JWT 토큰 검증 | BE 인증 API 연동 PR |
| secure cookie 속성 | 쿠키 발급 구현 시 |
