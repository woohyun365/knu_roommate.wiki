# PR #54 리뷰 결정: development mock DB + 성별 전환 DX 개선

- PR: `enhance/dev-mock-db -> dev`
- 리뷰 소스: codex-review
- 결정일: 2026-03-05

---

## 리뷰 요약

| # | 심각도 | 항목 | 판단 |
|---|--------|------|------|
| 1 | CRITICAL | production에서 /main 로딩 고정 | 적용 (심각도 하향) |
| 2 | HIGH | require() lint 에러 | 적용 |
| 3 | MEDIUM | 성별 쿼리 전환 반영 불안정 | 무시 |
| 4 | LOW | 코드 발송 결과 미확인 상태 전환 | 적용 |

---

## 상세 분석

### #1. [CRITICAL→MEDIUM] production에서 /main 로딩 고정

- **파일**: `useCurrentUser.ts:17-20`, `Main.tsx:370-376`
- **지적**: production에서 `setUser(null)` → Main이 로딩 화면에 고정
- **유효성**: 유효 — production에서 /main 진입 불가

**판단: 적용 — 단, 심각도를 MEDIUM으로 하향**

**근거**:
1. PR #48에서 `proxy.ts`가 production에서 `auth-token` 쿠키 없으면 `/login`으로 리다이렉트하므로, production에서 `/main`에 도달하는 경로 자체가 현재 없음
2. 그러나 BE 연동 후 정상 로그인 시 도달 가능해지므로 수정은 필요
3. production 경로에서 user가 null이면 `/login`으로 리다이렉트하는 것이 적절

**해결**:
```ts
// useCurrentUser.ts — production 경로
} else {
  // TODO: BE 연동 시 fetch('/api/user/me')로 교체
  // user가 null이면 Main에서 /login 리다이렉트
  setUser(null);
}
```
```ts
// Main.tsx — user null 시 리다이렉트
if (!isLoading && !user) {
  router.push('/login');
  return null;
}
```

### #2. [HIGH] require() lint 에러

- **파일**: `api/auth.ts:28`
- **지적**: `require()` 사용이 `@typescript-eslint/no-require-imports` 위배
- **유효성**: 확인 필요 — 현재 ESLint 설정에서 실제로 에러가 발생하는지 검증

**판단: 적용 — dynamic import로 교체**

**해결**:
```ts
// require() 대신 async dynamic import
async function getMockDb() {
  if (process.env.NODE_ENV === 'development') {
    const { mockDb } = await import('@/__fixtures__/mock-db');
    return mockDb;
  }
  return null;
}
```
authApi의 각 함수가 이미 async이므로 `await getMockDb()`로 자연스럽게 전환 가능.

### #3. [MEDIUM] 성별 쿼리 전환 반영 불안정

- **파일**: `useCurrentUser.ts:24`, `Main.tsx:35`
- **지적**: effect가 빈 의존성이라 URL 변경 시 반영 안 됨
- **유효성**: 유효하지만 의도된 동작

**판단: 무시**

**근거**:
1. `?gender=F`는 **페이지 로드 시 1회 적용**하는 프리셋 전환 용도. 런타임 중 URL을 바꿔가며 전환하는 시나리오가 아님
2. 성별을 바꾸려면 `/main?gender=F`로 새로 접속하면 됨 (페이지 전체 리로드)
3. `MainContent`가 `initialUser`를 `useState`로 받는 것은 "초기값 이후 로컬 수정 가능" 패턴 (프로필 편집 등)
4. searchParams를 의존성에 추가하면 오히려 프로필 편집 중 URL 변경으로 user가 리셋되는 부작용 발생

### #4. [LOW] 코드 발송 결과 미확인 상태 전환

- **파일**: `PasswordReset.tsx:35-40`, `StepEmailVerification.tsx:61-67`
- **지적**: sendVerificationCode 결과를 확인하지 않고 타이머/단계 전환 진행
- **유효성**: 유효 — 발송 실패 시에도 성공처럼 표시

**판단: 적용**

**해결**: sendVerificationCode의 응답을 확인하고 실패 시 에러 표시
```ts
// StepEmailVerification.tsx
const result = await authApi.sendVerificationCode(email);
if (result.success) {
  setIsCodeSent(true);
  startCountdown();
} else {
  setEmailError(result.error ?? '인증 코드 전송에 실패했습니다.');
}
setIsSending(false);
```

---

## 최종 결정

**조건부 Merge — 3건 수정 후 승인**

| # | 수정 항목 | 규모 |
|---|----------|------|
| 1 | production에서 user null 시 /login 리다이렉트 | S |
| 2 | require() → async dynamic import 전환 | S |
| 4 | sendVerificationCode 결과 기반 분기 처리 | S |
