# PR #47 Code Review: 세션 가드 적용 및 만료 fail-close 전환

> **PR**: `refactor/pr1-session-guard-expiry -> dev`
> **변경 파일**: 2개 (+20 / -2)
> **리뷰 일자**: 2026-03-05

## 개요

`/main` 경로에 middleware 기반 세션 가드가 추가되었고, 매칭 요청 만료 판정은 invalid/empty `expiresAt`을 만료로 처리하는 fail-close로 강화됐다.

`isRequestExpired` 변경 자체는 안정성 개선이지만, 세션 가드와 로그인 상태 연결이 빠져 있어 현재 브랜치 단독 머지 시 접근 회귀가 발생한다.

---

## 이슈 목록

### [CRITICAL] 세션 쿠키 발급 경로 부재로 `/main` 접근 불가

**파일**: `apps/web/src/middleware.ts:5`, `apps/web/src/login/Login.tsx:51`

middleware는 `auth-token` 쿠키가 없으면 `/login`으로 리다이렉트한다:

```ts
const token = request.cookies.get('auth-token');
if (!token) return NextResponse.redirect(new URL('/login', request.url));
```

하지만 이 브랜치에는 로그인 성공 시 해당 쿠키를 설정하는 코드가 없다(로그인은 단순 `router.push('/main')`만 수행).

즉, 현재 상태로는 로그인 후에도 `/main` 진입이 차단된다.

---

### [MEDIUM] 인증 판정이 쿠키 “존재 여부”만 확인되어 위조 쿠키를 허용

**파일**: `apps/web/src/middleware.ts:5-10`

토큰 유효성(서명/만료/포맷) 검증 없이 존재 여부만 확인하므로, 임의 쿠키 주입으로 보호 경로를 통과할 수 있다.

---

### [LOW] fail-close 신규 분기(빈 값/invalid 날짜) 테스트 부재

**파일**: `apps/web/src/utils/matchRequest.ts:15-19`, `apps/web/src/utils/__tests__/matchRequest.test.ts:44`

`isRequestExpired`에 신규 분기가 추가됐지만 테스트는 기존의 과거/미래/현재 시각 케이스만 포함한다.

```ts
if (!request.expiresAt) return true;
if (!Number.isFinite(new Date(request.expiresAt).getTime())) return true;
```

---

## 요약 테이블

| 심각도 | 항목 | 파일 |
|--------|------|------|
| CRITICAL | 세션 쿠키 발급 경로 부재로 `/main` 접근 차단 | `middleware.ts:5`, `Login.tsx:51` |
| MEDIUM | 쿠키 존재 여부만으로 인증 판정 | `middleware.ts:5-10` |
| LOW | fail-close 신규 분기 테스트 부재 | `matchRequest.ts:15-19`, `matchRequest.test.ts:44` |

## 권장 조치

- 머지 전 최소한 로그인 성공 경로와 세션 가드를 연결(쿠키 설정 또는 대체 세션 소스 연동).
- middleware 인증 체크는 유효성 검증(또는 검증 가능한 토큰 구조)으로 강화.
- `isRequestExpired`의 empty/invalid 입력 케이스 테스트 추가.

