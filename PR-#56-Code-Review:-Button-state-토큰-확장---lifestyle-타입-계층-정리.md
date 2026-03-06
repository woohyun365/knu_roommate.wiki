# PR #56 Code Review: Button state 토큰 확장 + lifestyle/타입 계층 정리

> **PR**: `refactor/pr7-design-system-types -> dev`
> **변경 파일**: 7개 (+54 / -20)
> **리뷰 일자**: 2026-03-06

## 개요

`Button.loading` 도입, lifestyle 정렬 상수 이동, `AdditionalProfile` 타입 분리를 수행한 PR이다.

방향은 맞지만, "단일 출처 + 컴파일 타임 일치성" 목표 관점에서 아직 회귀 여지가 남아 있다.

---

## 이슈 목록

### [MEDIUM] `AdditionalProfile` 도메인 값이 상수/타입 이중 정의로 분리되어 드리프트 위험

**파일**: `apps/web/src/types/additional-profile.ts:1`, `apps/web/src/constants/additional-profile.ts:10`, `apps/web/src/main/tabs/ProfileTab.tsx:172`

`College`/`Grade`/`TempSensitivity`를 `types/additional-profile.ts`에서 수동 유니온으로 정의하면서,
실제 선택지 상수(`COLLEGES`, `GRADES`, `TEMPERATURE_SENSITIVITY`)와 타입의 단일 출처 관계가 끊겼다.

```ts
// types/additional-profile.ts
export type College = 'IT대' | ... | '자유전공';

// constants/additional-profile.ts
export const COLLEGES = ['IT대', ... , '자유전공'] as const;
```

향후 상수만 수정될 경우 타입이 자동 동기화되지 않아, 값 추가/수정 시 누락 가능성이 생긴다.

---

### [MEDIUM] lifestyle 정렬 상수가 `LifestyleData`와 타입으로 연결되지 않아 확장 회귀 가능

**파일**: `apps/web/src/constants/lifestyle.ts:36`, `apps/web/src/utils/matchScore.ts:27`

정렬 상수를 constants로 이동했지만, `scoreOrdered`는 여전히 `readonly string[]`를 받는다.

```ts
function scoreOrdered(..., order: readonly string[]) { ... }
```

따라서 `LifestyleData` enum이 늘어나도(예: bedtime 신규 값) 정렬 배열 누락을 컴파일 타임에 잡지 못한다. 누락 시 `indexDistance`가 `-1`을 반환해 해당 항목 점수가 0으로 고정될 수 있다.

---

### [LOW] `Button.loading` 표시가 `"..."` 텍스트로만 처리되어 접근성/상태 전달이 약함

**파일**: `apps/web/src/components/Button.tsx:47`, `apps/web/src/components/Button.tsx:50`

`aria-busy`는 추가됐지만, 사용자에게는 단순 `"..."`만 노출된다.

```tsx
aria-busy={loading ? 'true' : undefined}
{loading ? '...' : children}
```

로딩 상태를 명확히 전달하려면 시각적 스피너와 의미 있는 텍스트(예: "전송 중") 조합이 더 안전하다.

---

## 테스트/검증 결과

- `pnpm --filter web exec tsc --noEmit`: PASS
- `pnpm --filter web exec vitest run`: PASS (23/23)
- `pnpm --filter web exec eslint src`: FAIL (레포 기존 이슈 포함)
  - `src/hooks/useExpiryCountdown.ts` error
  - `src/main/Main.tsx` error
  - warning 2건
- PR #56 변경 파일 대상 eslint: PASS

## 수동 테스트 필요 항목

다음은 코드만으로 확정 불가하여 수동(UI) 테스트 또는 컴포넌트 테스트가 필요하다.

- Button `loading` 상태에서 스피너/비활성화 동작 확인
- 기존 Button 사용처(`primary`, `outline`, `danger`, `secondary`) 시각 회귀 확인
- lifestyle 도메인 값 확장 시(신규 enum 추가) 점수 계산/빌드 회귀 시나리오 확인

## 요약 테이블

| 심각도 | 항목 | 파일 |
|--------|------|------|
| MEDIUM | AdditionalProfile 상수/타입 이중 정의로 드리프트 위험 | `types/additional-profile.ts`, `constants/additional-profile.ts` |
| MEDIUM | lifestyle 정렬 상수 타입 제약 부재 | `constants/lifestyle.ts`, `utils/matchScore.ts` |
| LOW | Button loading 상태 전달 약함(`...`) | `components/Button.tsx` |

## 권장 조치

- `College`/`Grade`/`TempSensitivity`를 상수 기반 파생 타입으로 재결합해 단일 출처 복원.
- 정렬 상수에 `satisfies`/헬퍼 타입을 적용해 `LifestyleData`와 컴파일 타임 동기화.
- `Button.loading` 상태 UI를 스피너 + 명시 텍스트(또는 `aria-live`)로 보강.
