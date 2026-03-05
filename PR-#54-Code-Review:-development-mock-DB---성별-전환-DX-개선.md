# PR #54 Code Review: development mock DB + 성별 전환 DX 개선

> **PR**: `enhance/dev-mock-db -> dev`
> **변경 파일**: 7개 (+223 / -36)
> **리뷰 일자**: 2026-03-05

## 개요

development 환경에서 인증/회원 플로우를 빠르게 검증하기 위해 인메모리 mock DB를 도입하고, `/main?gender=F` 같은 쿼리 기반 사용자 프리셋 전환 기능을 추가한 PR이다.

방향은 유용하지만, production fallback 경로와 사용자 로딩 동기화 방식에서 실제 동작을 막는 이슈가 있다.

---

## 이슈 목록

### [CRITICAL] `NODE_ENV !== 'development'`에서 `/main`이 로딩 화면에 고정

**파일**: `useCurrentUser.ts:17-20`, `Main.tsx:370-376`

`useCurrentUser`가 production 경로에서 `setUser(null)`만 설정하고, `Main`은 `!user`일 때 계속 로딩 UI를 렌더링한다.

```ts
// useCurrentUser.ts
setUser(null);

// Main.tsx
if (isLoading || !user) { return <...>로딩 중...</...>; }
```

결과적으로 production 모드에서 `/main` 진입이 불가능하다.

---

### [HIGH] `require()` 사용으로 lint 에러 발생 (머지 게이트 차단 가능)

**파일**: `api/auth.ts:28`

```ts
const getMockDb = () =>
  process.env.NODE_ENV === 'development' ? require('@/__fixtures__/mock-db').mockDb : null;
```

현재 규칙 `@typescript-eslint/no-require-imports`에 위배되어 ESLint 에러가 발생한다.

---

### [MEDIUM] `?gender=F` 전환이 런타임에서 반영되지 않을 수 있음

**파일**: `useCurrentUser.ts:24`, `Main.tsx:35`

`useCurrentUser` effect가 빈 의존성(`[]`)이라 search param 변화를 추적하지 않고, `MainContent`는 `initialUser`를 `useState`로 1회 스냅샷한다.

```ts
useEffect(() => { ... }, []); // searchParams 미추적
const [user, setUser] = useState<UserProfile>(initialUser); // 초기값 1회 반영
```

URL 쿼리로 성별을 바꿔도 기대한 프로필 전환이 즉시 반영되지 않을 수 있다.

---

### [LOW] 인증 코드 발송 성공 여부를 확인하지 않고 단계 전환

**파일**: `PasswordReset.tsx:35-40`, `StepEmailVerification.tsx:61-67`

코드 발송 API 결과(`success`)를 확인하지 않고 타이머 시작/다음 단계 표시를 진행한다.

```ts
authApi.sendVerificationCode(email);
startCountdown();
setCurrentStep('verification');
```

실패 상황에서도 사용자에게 발송 성공처럼 보일 수 있다.

---

## 요약 테이블

| 심각도 | 항목 | 파일 |
|--------|------|------|
| CRITICAL | production에서 `/main` 로딩 고정 | `useCurrentUser.ts:17-20`, `Main.tsx:370-376` |
| HIGH | `require()` lint 에러 | `api/auth.ts:28` |
| MEDIUM | 성별 쿼리 전환 반영 불안정 | `useCurrentUser.ts:24`, `Main.tsx:35` |
| LOW | 코드 발송 결과 미확인 상태 전환 | `PasswordReset.tsx:35-40`, `StepEmailVerification.tsx:61-67` |

## 권장 조치

- production 경로에서 `user`를 null로 고정하지 말고, 최소한 명시적 에러 상태/리다이렉트 경로를 분리.
- `require()` 대신 lint 규칙과 양립 가능한 dynamic import 패턴으로 정리.
- `useCurrentUser`의 search param 반응성과 `MainContent` 초기값 동기화 정책을 명확히 정의.
- 인증 코드 발송 API의 성공/실패에 따라 타이머 및 단계 전환을 분기 처리.

