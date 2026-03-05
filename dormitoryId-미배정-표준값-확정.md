# dormitoryId 미배정 표준값 확정

- 일시: 2026-03-05
- 상태: 결정됨
- 관련 Finding: [O-16](https://github.com/woohyun365/knu_roommate/wiki/%EB%A6%AC%ED%8C%A9%ED%86%A0%EB%A7%81-%EC%A7%80%EC%A0%90-%EB%B6%84%EC%84%9D#medium--%EC%A4%91%EA%B8%B0-%EC%B2%98%EB%A6%AC-%ED%95%84%EC%9A%94) (B-P2-02, [Issue#39](https://github.com/woohyun365/knu_roommate/issues/39))

---

## 문제

건물 미배정 판정 기준이 코드 위치별로 `null`과 `UNASSIGNED_ID` 두 가지로 혼재되어 있다.

- `HomeTab.tsx:86` — `user.dormitoryId === UNASSIGNED_ID`로 판정
- `Main.tsx:286` — `user.dormitoryId === null`로 판정 (BuildingSelectModal 노출 조건)
- 향후 API 연동 시 서버-클라이언트 간 계약이 불명확해짐

---

## 검토한 옵션

### A. `null`을 표준값으로 사용

`dormitoryId: string | null`에서 `null`이 "미배정"을 의미한다. `UNASSIGNED_ID`는 "사용자가 명시적으로 미배정을 선택한 상태"로 의미를 분리한다.

**장점**
- TypeScript의 nullable 타입과 자연스럽게 일치
- API 응답에서 값이 없는 필드를 `null`로 표현하는 것이 REST/JSON 관례
- 조건 분기가 `if (!dormitoryId)` 형태로 단순화됨

**단점**
- "아직 선택 안 함"과 "의도적으로 미배정"을 구분하려면 별도 플래그 필요

### B. `UNASSIGNED_ID` 상수를 표준값으로 사용

`dormitoryId`는 항상 `string`이며, 미배정 시 `UNASSIGNED_ID` 상수를 사용한다.

**장점**
- null 체크 대신 명시적 상수 비교로 의도가 드러남
- 모든 분기에서 `string` 타입으로 통일

**단점**
- API 계약 시 서버에도 이 상수를 공유해야 함
- `null`이 아닌 값이므로 JSON 직렬화 시 불필요한 필드가 전송됨

---

## 결정: A 채택 (null 기반)

`dormitoryId: string | null`에서 `null`을 "미배정"의 단일 표준값으로 사용한다.

**이유**
- 국내 서비스이며 BE API 설계가 아직 진행 전이므로, 지금 표준을 잡으면 API 계약 설계 시 그대로 반영 가능
- TypeScript nullable + JSON 관례와 일치하여 별도 변환 불필요
- `UNASSIGNED_ID`는 "사용자가 명시적으로 미배정을 선택함"을 표현하는 용도로 유지하되, 미배정 판정 유틸 `isDormitoryAssigned(id)`에서 두 케이스를 모두 처리

---

## 구현 방향

### 공통 유틸 추가

```ts
// utils/dormitory.ts
export function isDormitoryAssigned(dormitoryId: string | null): boolean {
  return dormitoryId !== null && dormitoryId !== UNASSIGNED_ID;
}
```

### 변경 대상

| 파일 | 변경 |
|------|------|
| `HomeTab.tsx` | `user.dormitoryId === UNASSIGNED_ID` -> `!isDormitoryAssigned(user.dormitoryId)` |
| `Main.tsx` | `user.dormitoryId === null` -> `!isDormitoryAssigned(user.dormitoryId)` |
| 기타 판정 위치 | 동일 유틸 사용으로 통일 |
