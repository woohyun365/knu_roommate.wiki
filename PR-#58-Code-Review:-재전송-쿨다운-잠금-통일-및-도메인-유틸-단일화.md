# PR #58 Code Review: 재전송 쿨다운/잠금 통일 및 도메인 유틸 단일화

> **PR**: `refactor/pr6-timer-domain-util -> dev`
> **변경 파일**: 6개 (+108 / -41)
> **리뷰 일자**: 2026-03-06

## 개요

비밀번호 재설정 플로우의 재전송 잠금/쿨다운, `Main.tsx` 가이드 타이머 cleanup, `isDormitoryAssigned` 공통 유틸 도입을 포함한 PR이다.

변경 방향은 타당하지만, 재전송 잠금 정책은 특정 사용자 경로에서 우회 가능하며 타이머 cleanup도 경계 케이스가 남아 있다.

---

## 이슈 목록

### [MEDIUM] 비밀번호 재설정 쿨다운이 "뒤로가기" 경로에서 우회 가능

**파일**: `apps/web/src/password-reset/PasswordReset.tsx:39`, `apps/web/src/password-reset/PasswordReset.tsx:66`, `apps/web/src/password-reset/components/StepEmail.tsx:47`

`handleSendCode`는 `isSending`만 가드하고 `isActive`는 가드하지 않는다.

```ts
if (isSending) return;
```

동시에 인증 단계에서 뒤로가기가 허용되어 이메일 단계로 돌아갈 수 있다.

```ts
if (currentStep === 'verification') setCurrentStep('email');
```

이 상태에서 이메일 단계의 "인증 코드 전송" 버튼은 다시 활성화되어, 카운트다운이 남아 있어도 재전송 요청을 다시 보낼 수 있다. 즉, PR 목표였던 "재전송 쿨다운/잠금 통일"이 경로별로 일관되게 적용되지 않는다.

---

### [LOW] `timeoutRef`가 마지막 타이머만 추적해 경계 케이스에서 cleanup 보장이 약함

**파일**: `apps/web/src/password-reset/PasswordReset.tsx:32`, `apps/web/src/password-reset/PasswordReset.tsx:45`

`setTimeout` 재설정 전에 기존 타이머를 `clearTimeout`하지 않고 `timeoutRef.current`를 덮어쓴다.

```ts
timeoutRef.current = setTimeout(() => {
  setCurrentStep('verification');
}, 500);
```

cleanup 시점에는 `timeoutRef.current`(마지막 예약 ID)만 정리되므로, 짧은 시간 내 다중 예약이 생기면 이전 예약을 추적하지 못할 수 있다. 이 경우 "unmount 후 setState 경고 없음" 목표를 강하게 보장하기 어렵다.

---

## 테스트/검증 결과

- `pnpm --filter web exec tsc --noEmit`: PASS
- `pnpm --filter web exec vitest run`: PASS (`23 passed`)
- `pnpm --filter web exec eslint src`: FAIL (기존 레포 이슈로 실패)
- 변경 파일 대상 eslint: PASS
  - `src/main/Main.tsx`
  - `src/main/tabs/HomeTab.tsx`
  - `src/main/tabs/RoommateListTab.tsx`
  - `src/password-reset/PasswordReset.tsx`
  - `src/password-reset/components/StepVerification.tsx`
  - `src/utils/dormitory.ts`

## 수동 테스트 필요 항목

다음 항목은 컴포넌트 동작 확인(수동/UI 테스트)이 필요하다.

- 비밀번호 재설정 단계 전환 중 재전송 쿨다운 우회 불가 확인
- 카운트다운 만료 메시지 노출 확인
- 재전송 중 버튼 비활성화 및 연타 차단 확인
- unmount 후 `setState` 경고 미발생 확인

## 요약 테이블

| 심각도 | 항목 | 파일 |
|--------|------|------|
| MEDIUM | 재전송 쿨다운 뒤로가기 우회 가능 | `PasswordReset.tsx:39`, `PasswordReset.tsx:66` |
| LOW | `timeoutRef` 마지막 예약만 추적 | `PasswordReset.tsx:32`, `PasswordReset.tsx:45` |

## 권장 조치

- `handleSendCode` 가드에 `isActive`를 포함해 단계와 무관하게 재전송 정책을 강제.
- 새 timeout 예약 전에 기존 `timeoutRef.current`를 정리해 cleanup 보장을 강화.
- 위 동작을 커버하는 PasswordReset 통합 테스트(또는 최소 컴포넌트 테스트) 추가.
