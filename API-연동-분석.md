# API Integration Review (20260304-review-final-01)

근거 범위: `workers/worker-1.md` ~ `workers/worker-4.md`.
주의: 워커 산출물에 실제 REST URI가 없는 항목은 `logical surface`로 표기했다.

## 1) Endpoint & Callsite Map

| endpoint_or_service                        | method               | request_source(file:line)                                              | response_consumer(file:line)                     | auth_boundary        | notes                                                                       |
| ------------------------------------------ | -------------------- | ---------------------------------------------------------------------- | ------------------------------------------------ | -------------------- | --------------------------------------------------------------------------- |
| auth.login (logical)                       | POST (expected)      | apps/web/src/login/Login.tsx:49                                        | apps/web/src/login/Login.tsx:49                  | public -> private    | 현재 서버 호출 증거 없이 클라이언트 하드코딩 자격증명으로 성공 처리 (W1-01) |
| auth.signup.verifyEmailCode (logical)      | POST (expected)      | apps/web/src/signup/components/StepEmailVerification.tsx:71            | apps/web/src/signup/Signup.tsx:45                | public               | 클라이언트 상수 비교로 단계 전이 (W1-02)                                    |
| auth.passwordReset.verifyCode (logical)    | POST (expected)      | apps/web/src/password-reset/components/StepVerification.tsx:35         | apps/web/src/password-reset/PasswordReset.tsx:34 | public               | 클라이언트 상수 비교로 단계 전이 (W1-03)                                    |
| auth.signup.createAccount (logical)        | POST (required)      | apps/web/src/signup/Signup.tsx:45, apps/web/src/signup/Signup.tsx:97   | apps/web/src/signup/components/StepComplete.tsx  | private (on success) | 완료 단계 전환만 있고 생성 mutation 증거 부재 (W1-05)                       |
| auth.passwordReset.resetPassword (logical) | POST (required)      | apps/web/src/password-reset/components/StepNewPassword.tsx:28          | apps/web/src/password-reset/PasswordReset.tsx:84 | public -> private    | 완료 화면 노출 전 서버 반영 호출 증거 부재 (W1-04)                          |
| session.guard.main (logical)               | middleware/SSR check | apps/web/src/app/main/page.tsx:9                                       | apps/web/src/app/main/page.tsx:9                 | private              | 라우트 엔트리 세션 검증 증거 부재 (W1-06)                                   |
| matchRequests.list/pending (logical)       | GET                  | apps/web/src/main/Main.tsx:264, apps/web/src/main/tabs/HomeTab.tsx:149 | apps/web/src/main/Main.tsx:210                   | private              | 만료 재검증/invalid date fail-close 누락 (W2-01, W4-01)                     |
| profiles.list (logical)                    | GET                  | apps/web/src/main/tabs/RoommateListTab.tsx:16                          | apps/web/src/main/tabs/RoommateListTab.tsx:232   | private              | fixture 직접 import와 주입 데이터 혼합으로 계약 단일화 실패 (W2-03)         |

## 2) Findings

Schema:
`[id][severity][file:line][api_surface][problem][user_impact][technical_impact][fix_direction][effort]`

[API-01][Critical][apps/web/src/login/Login.tsx:49][auth.login][서버 인증 응답 없이 클라이언트 하드코딩 자격증명으로 로그인 성공 처리][비인증 사용자가 로그인 우회로 메인 진입 가능][인증 경계가 프런트 상태로 대체되어 보안 정책 붕괴][로그인 성공 판정을 서버 응답 기반으로 고정하고 테스트 분기를 prod 번들에서 제거][S]

- merged_from: `W1-01`

[API-02][Critical][apps/web/src/signup/components/StepEmailVerification.tsx:71, apps/web/src/password-reset/components/StepVerification.tsx:35][auth.signup.verifyEmailCode / auth.passwordReset.verifyCode][인증코드 검증이 클라이언트 상수 비교로 처리됨][메일 소유 검증 없이 가입/재설정 단계 우회 가능][secret exposure + API 계약 우회로 계정 검증 무결성 훼손][코드 검증을 서버로 이전하고 시도 횟수/만료 정책을 서버 응답으로 통일][M]

- merged_from: `W1-02`, `W1-03`

[API-03][High][apps/web/src/password-reset/components/StepNewPassword.tsx:28, apps/web/src/password-reset/PasswordReset.tsx:84, apps/web/src/signup/Signup.tsx:45, apps/web/src/signup/Signup.tsx:97][auth.passwordReset.resetPassword / auth.signup.createAccount][완료 단계가 실제 mutation 없이 로컬 단계 전환만 수행됨][사용자는 성공으로 인식하지만 계정 상태 불일치 가능][서버 상태와 UI 상태가 분리되어 데이터 무결성/지원 비용 악화][완료 직전 mutation 강제 + 실패/재시도/중복 제출 방지 UX 추가][L]

- merged_from: `W1-04`, `W1-05`

[API-04][High][apps/web/src/app/main/page.tsx:9][session.guard.main][메인 라우트에서 세션 검증 경계가 확인되지 않음][비로그인 deep-link 접근 가능][인증 진입점이 분산되어 경계 누락 회귀 위험][middleware 또는 서버 컴포넌트 레벨에서 세션 검증 단일화][M]

- merged_from: `W1-06`

[API-05][High][apps/web/src/main/tabs/RoommateListTab.tsx:16, apps/web/src/main/Main.tsx:19, apps/web/src/main/Main.tsx:302][profiles.list + match data layer][탭별 데이터 소스가 fixture/API 주입 혼합 구조][탭 간 사용자 정보/매칭 상태 불일치 노출][mock/prod parity 붕괴로 API 전환 시 회귀 범위 확대][단일 query/cache layer로 데이터 주입 경로 통일][M]

- merged_from: `W2-03`

[API-06][High][apps/web/src/main/Main.tsx:210, apps/web/src/main/tabs/HomeTab.tsx:149, apps/web/src/utils/matchRequest.ts:16][matchRequests expiration contract][만료 판단이 stale 파생상태 + invalid 날짜 fail-open 파싱에 의존][만료 요청 수락 또는 슬롯 고착으로 요청 실패/혼란 발생][요청 상태머신 신뢰도 저하 및 정책 위반 축적][fail-close 파서 + accept 시점 재검증 + 주기 재계산으로 상태 전이 단일화][M]

- merged_from: `W2-01`, `W4-01`

[API-07][High][apps/web/src/hooks/useExpiryCountdown.ts:12][countdown payload contract][invalid `expiresAt` 처리 분기 부재로 `NaN` 카운트다운 지속][사용자는 남은 시간 정보를 신뢰할 수 없음][잘못된 payload가 렌더 루프를 유발해 UI 안정성 저하][유한값 검증(`Number.isFinite`) 후 invalid 입력 즉시 만료 처리][S]

- merged_from: `W4-02`

[API-08][Medium][apps/web/src/password-reset/components/StepVerification.tsx:84, apps/web/src/password-reset/PasswordReset.tsx:34][verification resend policy][재전송 요청에 쿨다운/전송중 잠금이 없음][오입력 복구 중 중복 요청/혼란 증가][status/error/retry 정책이 플로우 간 비일관][재전송 상태머신(잠금/남은시간/실패 사유)을 공통 정책으로 통일][S]

- merged_from: `W1-07`

## 3) Contract / Error Handling Gaps

- Request/response 계약 불일치: 인증/가입/재설정의 핵심 단계가 서버 mutation 없이 UI 단계 전환으로 대체됨 (`API-01~API-03`).
- Runtime payload 검증 누락: `expiresAt` invalid 값 fail-close가 없어 상태머신/카운트다운이 오동작 (`API-06`, `API-07`).
- Status/error 매핑 공백: 재전송 경로에서 쿨다운, 중복 submit, 실패 사유 매핑이 부재 (`API-08`).
- Session 만료/인증 경계: `/main` 진입점 서버 가드 부재 (`API-04`).
- Retry/timeout/cancellation: 인증코드/재전송 경로에서 정책적 제한 및 취소 흐름 확인 불가 (`API-08`).
- Cache invalidation/staleness: 탭별 데이터 소스 분리로 stale/불일치 가능 (`API-05`).
- Mock vs prod parity: List 탭 fixture 직접 import로 환경 간 데이터 패리티 붕괴 (`API-05`).

## 4) Priority shortlist

1. `API-01` + `API-02` - 인증 우회 경로를 즉시 차단해야 계정 경계가 복원됨.
2. `API-03` + `API-04` - 서버 mutation/세션 가드 부재를 해소해야 UI 성공과 실제 계정 상태가 일치함.
3. `API-06` + `API-07` - 만료 계약 fail-close를 적용해야 매칭 정책 오동작과 NaN UX를 동시에 축소함.

## 5) Open questions

- 실제 API URI/상태코드 계약(401/403/404/409/5xx)이 문서화되어 있는가? (현재 워커 산출물에는 logical surface만 존재)
- 인증코드 검증 실패 시 허용 시도 횟수와 잠금 정책을 서버가 단일 소스로 제공하는가?
- `dormitoryId` 미배정 canonical 값(`null` vs `UNASSIGNED_ID`)을 API 계약으로 확정할 수 있는가?
- 시즌 시간대 기준을 서버 응답으로 내릴지, 프런트 상수(`Asia/Seoul`)로 고정할지 정책 결정을 누가 소유하는가?
