# PR #51 리뷰 결정: 시간 검증 NaN 차단 + 시즌 시간대 Asia/Seoul 고정

- PR: `refactor/pr3-time-validation-timezone -> dev`
- 리뷰 소스: codex-review
- 결정일: 2026-03-05

---

## 리뷰 요약

| # | 심각도 | 항목 | 판단 |
|---|--------|------|------|
| 1 | HIGH | 시즌 경계 계산의 시간대 고정 불완전 (start/end가 로컬 시간대 파싱) | 적용 |
| 2 | MEDIUM | toLocaleString 재파싱 방식 구현 의존 | 적용 |
| 3 | MEDIUM | invalid 전환 시 카운트다운 값 잔존 가능 | 적용 |

---

## 상세 분석

### #1. [HIGH] 시즌 경계 계산 시간대 고정 불완전

- **파일**: `constants/season.ts:16-19`
- **지적**: `today`는 KST로 만들었지만 `start`/`end`는 `new Date(string + 'T00:00:00')`로 로컬 시간대 파싱
- **유효성**: 유효 — KST가 아닌 환경에서 경계 판정 오류 발생 가능

**판단: 적용**

**해결**: start/end에도 KST 오프셋을 명시적으로 추가
```ts
const start = new Date(season.matchingStart + 'T00:00:00+09:00');
const end = new Date(season.matchingEnd + 'T23:59:59+09:00');
```

### #2. [MEDIUM] toLocaleString 재파싱 구현 의존

- **파일**: `constants/season.ts:10-12`
- **지적**: `new Date(new Date().toLocaleString('en-US', { timeZone: 'Asia/Seoul' }))` 패턴이 엔진별 파싱 차이 위험
- **유효성**: 유효 — 엔진 구현에 따라 파싱 실패 가능

**판단: 적용**

**해결**: toLocaleString 재파싱 대신 오프셋 기반 계산으로 교체
```ts
// KST = UTC+9
function nowInKST(): Date {
  const now = new Date();
  const utc = now.getTime() + now.getTimezoneOffset() * 60000;
  return new Date(utc + 9 * 3600000);
}
```
또는 start/end에 +09:00을 붙이면 nowInKST 자체가 불필요해질 수 있음 (Date 비교가 UTC epoch 기준이므로)

### #3. [MEDIUM] invalid 전환 시 카운트다운 값 잔존

- **파일**: `useExpiryCountdown.ts:30-38`
- **지적**: `isValid === false`일 때 early return만 하고 totalSeconds를 0으로 초기화하지 않음
- **유효성**: 유효 — 유효한 값에서 invalid로 전환 시 직전 카운트 잔존

**판단: 적용**

**해결**: invalid 분기에서 totalSeconds를 0으로 설정
```ts
if (!isValid) {
  setTotalSeconds(0);
  return;
}
```

---

## 최종 결정

**조건부 Merge — 3건 수정 후 승인**

| # | 수정 항목 | 규모 |
|---|----------|------|
| 1 | start/end 날짜에 +09:00 오프셋 명시 | S |
| 2 | nowInKST를 오프셋 기반으로 교체 (또는 #1로 불필요 시 제거) | S |
| 3 | invalid 분기에서 totalSeconds = 0 초기화 | S |
