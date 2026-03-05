# PR #51 Code Review: 시간 검증 NaN 차단 및 시즌 시간대 Asia/Seoul 고정

> **PR**: `refactor/pr3-time-validation-timezone -> dev`
> **변경 파일**: 3개 (+13 / -5)
> **리뷰 일자**: 2026-03-05

## 개요

만료 카운트다운에서 invalid 날짜를 방어하고, 시즌 활성 계산을 Asia/Seoul 기준으로 고정하려는 변경이다. 방향은 맞지만, 시즌 경계 계산이 여전히 런타임 로컬 시간대에 일부 의존하고 있어 정책(Asia/Seoul 고정)이 완전히 달성되지 않았다.

---

## 이슈 목록

### [HIGH] 시즌 경계 판정이 런타임 로컬 시간대에 영향받음 (KST 고정 불완전)

**파일**: `apps/web/src/constants/season.ts:16-19`

`today`는 KST 기준으로 만들었지만 `start`/`end`는 로컬 시간대로 파싱된다.

```ts
const today = nowInKST();
const start = new Date(season.matchingStart + 'T00:00:00');
const end = new Date(season.matchingEnd + 'T23:59:59');
```

서버/클라이언트가 KST가 아닌 시간대에서 실행되면, 시즌 시작/종료 경계가 KST 자정 기준에서 어긋날 수 있다.

---

### [MEDIUM] `toLocaleString` 결과를 `new Date(string)`으로 재파싱하는 방식은 구현 의존적

**파일**: `apps/web/src/constants/season.ts:10-12`

```ts
return new Date(new Date().toLocaleString('en-US', { timeZone: 'Asia/Seoul' }));
```

로케일 문자열 파싱은 엔진/런타임 구현 의존이어서, 환경에 따라 파싱 실패 또는 예기치 않은 해석이 발생할 수 있다.

---

### [MEDIUM] `useExpiryCountdown`에서 `expiresAt`이 invalid로 바뀔 때 이전 카운트가 남을 수 있음

**파일**: `apps/web/src/hooks/useExpiryCountdown.ts:30-38`

`isValid === false`일 때 effect를 종료만 하고 `totalSeconds`를 초기화하지 않는다.

```ts
if (!isValid) return;
```

유효한 값에서 invalid 값으로 변경되는 경우, 직전 카운트 값이 유지되어 `isExpired`/`timeLeft`가 잘못 표시될 수 있다.

---

## 요약 테이블

| 심각도 | 항목 | 파일 |
|--------|------|------|
| HIGH | 시즌 경계 계산의 시간대 고정 불완전 | `constants/season.ts:16-19` |
| MEDIUM | 로케일 문자열 재파싱 방식 구현 의존 | `constants/season.ts:10-12` |
| MEDIUM | invalid 전환 시 카운트다운 값 잔존 가능 | `hooks/useExpiryCountdown.ts:30-38` |

## 권장 조치

- 시즌 시작/종료 시각도 KST로 명시적으로 정규화해 비교.
- 문자열 재파싱 대신 epoch 기반 계산 또는 명시적 시간대 변환 유틸 사용.
- `expiresAt` invalid 분기에서 `totalSeconds`를 즉시 0으로 동기화.

