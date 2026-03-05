# PR #49 Code Review: 인증 플로우 서버 기반 구조화

> **PR**: `refactor/pr2-auth-flow-scaffold -> dev`
> **변경 파일**: 7개 (+207 / -76)
> **리뷰 일자**: 2026-03-05

## 개요

하드코딩된 테스트 인증(계정/코드)을 제거하고 `authApi` 인터페이스를 도입해 로그인/회원가입/비밀번호 재설정 경로를 서버 호출 구조로 전환했다.

구조화 방향은 맞지만, 현재 mock 응답 정책과 예외 처리 방식 때문에 인증 플로우가 실사용 기준으로 막히는 문제가 있다.

---

## 이슈 목록

### [CRITICAL] `authApi`가 모든 요청을 항상 실패로 반환하여 인증 플로우가 완료되지 않음

**파일**: `apps/web/src/api/auth.ts:25-53`

`login`, `verifyEmailCode`, `signup`, `resetPassword`, `verifyResetCode`가 모두 `success: false`를 고정 반환한다.

```ts
return { success: false, error: '서버 연동 준비 중입니다.' };
```

이 PR 단독 머지 기준으로 로그인/회원가입/비밀번호 재설정 완료 경로가 모두 차단된다.

---

### [HIGH] 비동기 호출 실패(throw) 시 사용자 오류 메시지 없이 예외 전파

**파일**:
- `apps/web/src/login/Login.tsx:50-59`
- `apps/web/src/signup/Signup.tsx:56-71`
- `apps/web/src/signup/components/StepEmailVerification.tsx:73-85`
- `apps/web/src/password-reset/components/StepVerification.tsx:36-47`
- `apps/web/src/password-reset/components/StepNewPassword.tsx:36-47`

대부분 `try/finally`만 있고 `catch`가 없어, 실제 네트워크 에러가 throw되면 사용자 친화적 에러 처리 없이 상위로 전파된다.

---

### [MEDIUM] 회원가입 제출 payload에 lifestyle/intro 누락 (수집 데이터 미전달)

**파일**: `apps/web/src/signup/Signup.tsx:59-63`

회원가입 최종 제출에서 API에 전달하는 값이 `email/password/nickname`뿐이라, 4단계에서 수집한 `lifestyle`, `intro`는 전송되지 않는다.

```ts
await authApi.signup({
  email,
  password: basicInfo.password,
  nickname: basicInfo.nickname,
});
```

현재 단계에서는 스캐폴딩일 수 있으나, 실제 연동 시 데이터 누락 위험이 크다.

---

### [LOW] 제출 중 완료 버튼을 비활성화하지 않고 no-op 핸들러로 우회

**파일**: `apps/web/src/signup/Signup.tsx:134`, `apps/web/src/signup/components/StepLifestyleProfile.tsx:167`

`isSubmitting`일 때 `onNext={() => {}}`를 전달해 클릭 동작을 무시한다. 버튼 상태가 그대로 보여 사용자 입장에서 “클릭이 안 먹는” 동작으로 인식될 수 있다.

---

## 요약 테이블

| 심각도 | 항목 | 파일 |
|--------|------|------|
| CRITICAL | `authApi` 고정 실패 응답으로 인증 플로우 완료 불가 | `api/auth.ts:25-53` |
| HIGH | 비동기 예외 throw 시 사용자 오류 처리 부재 | `Login.tsx:50-59` 외 4곳 |
| MEDIUM | 회원가입 payload에 lifestyle/intro 누락 | `Signup.tsx:59-63` |
| LOW | 제출 중 완료 버튼 no-op 처리로 UX 혼란 | `Signup.tsx:134`, `StepLifestyleProfile.tsx:167` |

## 권장 조치

- 머지 전략을 분리: UI 스캐폴딩 머지와 “실제 성공 가능한 인증 플로우” 머지를 구분.
- `authApi` 호출부 공통 에러 처리 정책(throw/catch + 사용자 메시지) 확정.
- 회원가입 API 계약에 lifestyle/intro 포함 여부를 명확히 하고 타입에 반영.
- 제출 중 상태는 no-op 대신 버튼 disabled + 로딩 라벨로 표현.

