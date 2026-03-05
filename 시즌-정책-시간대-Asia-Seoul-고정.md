# 시즌 정책 시간대 Asia/Seoul 고정

- 일시: 2026-03-05
- 상태: 결정됨
- 관련 Finding: [O-13](https://github.com/woohyun365/knu_roommate/wiki/%EB%A6%AC%ED%8C%A9%ED%86%A0%EB%A7%81-%EC%A7%80%EC%A0%90-%EB%B6%84%EC%84%9D#high--%EB%8B%A8%EA%B8%B0-%EC%B2%98%EB%A6%AC-%ED%95%84%EC%9A%94) (B-P1-04, [Issue#36](https://github.com/woohyun365/knu_roommate/issues/36))

---

## 문제

시즌 활성 계산(`isSeasonActive`)이 실행 환경의 로컬 시간대에 의존한다.
`constants/season.ts:11`에서 `new Date()`로 현재 시각을 구한 뒤 시즌 시작/종료와 비교하는데, 시간대 명시가 없어 동일한 절대 시각에서도 클라이언트 시간대에 따라 시즌 on/off 결과가 달라질 수 있다.

국내 대학 기숙사 서비스이므로 사용자 대부분이 KST(UTC+9)이지만, VPN/해외 접속 등 예외 케이스에서 정책 오동작 가능성이 있다.

---

## 검토한 옵션

### A. 프런트 상수로 Asia/Seoul 고정

시즌 날짜 비교 시 `Intl.DateTimeFormat`이나 직접 UTC 변환으로 `Asia/Seoul` 기준을 강제한다.

**장점**
- 서버 의존 없이 즉시 적용 가능
- 정책 시간대가 코드에 명시되어 의도가 명확

**단점**
- 정책 변경 시 코드 수정 + 배포 필요

### B. 서버 응답으로 시즌 활성 여부를 내려줌

서버가 시즌 상태를 판단하고 API 응답에 `isActive: boolean`을 포함한다.

**장점**
- 시간대 판단을 서버 단일 소스로 위임
- 정책 변경 시 서버만 수정

**단점**
- BE API가 아직 없는 현 단계에서 적용 불가
- SSR/Hydration mismatch 대응 별도 필요 (#26)

---

## 결정: A 채택 (프런트 Asia/Seoul 고정)

시즌 날짜 비교를 `Asia/Seoul` 시간대 기준으로 고정한다.

**이유**
- BE API 부재 상태에서 즉시 적용 가능한 유일한 방법
- 서비스 대상이 강원대 기숙사이므로 KST 고정이 정책적으로 자연스러움
- 향후 BE 연동 시 서버 응답 기반(옵션 B)으로 전환하더라도, 프런트 상수는 fallback으로 유지 가능

---

## 구현 방향

### 유틸 함수

```ts
// utils/dateInKST.ts
export function nowInKST(): Date {
  return new Date(
    new Date().toLocaleString('en-US', { timeZone: 'Asia/Seoul' })
  );
}
```

### 변경 대상

| 파일 | 변경 |
|------|------|
| `constants/season.ts` | `isSeasonActive` 내부의 `new Date()` -> `nowInKST()` |
| `HomeTab.tsx` | D-day 계산의 `new Date()` -> `nowInKST()` |
| 테스트 | 시간대별 시즌 판정 일관성 검증 케이스 추가 |
