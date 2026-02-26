# PR#14 Copilot 코드 리뷰 분석

## 개요

PR#14 (FE: 매칭 플로우 타입/상수/유틸 정의)에 대해 GitHub Copilot이 4개 코멘트를 작성했다.
각 코멘트의 유효성을 분석하고, 적용 여부와 해결 방안을 정리한다.

---

## 코멘트 분석

### #1. MatchDirection — 미사용 타입

- **파일**: `types/match.ts:4`
- **지적**: `MatchDirection` 타입이 정의만 되고 사용되지 않으므로, 향후 사용 주석을 추가하거나 제거하라
- **유효성**: 낮음
- **판단**: 무시

**근거**: `MatchDirection`은 DESIGN.md §2-A에 정의된 타입으로, Round 5 API 연동 시 요청/응답 타입에서 사용할 예정이다. 타입 파일은 도메인 모델을 선언하는 곳이므로, 당장 import되지 않더라도 관련 타입을 함께 정의해두는 것이 자연스럽다. 매 Round마다 타입 파일을 수정하는 것보다, 도메인 설계 시점에 한꺼번에 정의하는 것이 변경 이력 관리에도 유리하다. 주석을 달아두면 오히려 나중에 실제 사용 시 제거해야 하는 노이즈가 된다.

---

### #2. REQUEST_TTL_HOURS — 미사용 상수

- **파일**: `constants/match.ts:5`
- **지적**: `REQUEST_TTL_HOURS`가 실제 만료 로직에서 사용되지 않음. `expiresAt` 필드를 직접 참조하므로 상수의 역할을 명확히 하라
- **유효성**: 낮음
- **판단**: 무시

**근거**: `MATCH_POLICY` 객체는 매칭 정책을 한곳에 문서화하는 역할이다. `REQUEST_TTL_HOURS`는 `MAX_PENDING_REQUESTS`, `REJECTION_COOLDOWN_DAYS`와 함께 정책의 전체 그림을 보여준다. 실제 만료 판단은 서버가 제공하는 `expiresAt`을 사용하지만, 이 상수는 "서버의 TTL 정책이 48시간"이라는 도메인 지식을 프론트엔드 코드에 명시하는 것이다. 주석을 추가하면 상수 하나에 3줄 주석이 붙어 과도하다. 상수명(`REQUEST_TTL_HOURS`)과 값(`48`)만으로 의도가 충분히 전달된다.

---

### #3. toBeCloseTo — 잘못된 precision 파라미터

- **파일**: `utils/__tests__/matchRequest.test.ts:76`
- **지적**: `toBeCloseTo(NOW, -100)`의 두 번째 파라미터는 소수점 자릿수를 의미하며, `-100`은 10^100 범위를 허용하여 사실상 검증이 안 된다. `toBe(NOW)`로 변경하라
- **유효성**: 높음
- **판단**: 적용

**근거**: Copilot의 분석이 정확하다. `toBeCloseTo`의 두 번째 파라미터는 `numDigits`로, `|expected - received| < 10^(-numDigits) / 2` 공식을 사용한다. `-100`을 넣으면 허용 오차가 `10^100 / 2`가 되어 어떤 값이든 통과한다. 테스트에서 `vi.setSystemTime(NOW)`로 시간을 고정했으므로, `getRejectionCooldownEnd` 내부의 `new Date()`는 정확히 `NOW`를 반환한다. 따라서 `toBe(NOW)`로 정확히 비교하는 것이 올바르다.

**해결**:
```ts
// Before: 사실상 검증 안 됨
expect(result.getTime()).toBeCloseTo(NOW, -100);

// After: 정확한 비교
expect(result.getTime()).toBe(NOW);
```

---

### #4. rejectedByTarget — `find()` 대신 최신 거절 조회

- **파일**: `utils/matchRequest.ts:80-84`
- **지적**: `find()`는 첫 번째 매치를 반환하므로, 동일 유저에 대한 거절이 여러 건일 때 최신 거절이 아닐 수 있다. `filter()` + `reduce()`로 최신 거절을 찾아라
- **유효성**: 중간
- **판단**: 적용 (단순화된 방식)

**근거**: 지적 자체는 유효하다. 동일 유저에게 요청 → 거절 → 쿨다운 만료 → 재요청 → 재거절 시나리오에서, `find()`가 첫 번째(오래된) 거절을 반환하면 이미 만료된 쿨다운으로 판단할 수 있다. 다만 Copilot이 제안한 `filter()` + `reduce()` 코드는 7줄로 과도하다. `filter().sort()` 또는 역순 `findLast()`로 더 간결하게 해결할 수 있다.

**해결**:
```ts
// Before: 첫 번째 거절만 조회
const rejectedByTarget = requests.find(
  (r) => r.toUserId === targetUserId && r.status === 'REJECTED' && r.rejectedAt !== null,
);

// After: 최신 거절 조회 (sort 후 첫 번째)
const rejectedByTarget = requests
  .filter(
    (r) => r.toUserId === targetUserId && r.status === 'REJECTED' && r.rejectedAt !== null,
  )
  .sort((a, b) => new Date(b.rejectedAt!).getTime() - new Date(a.rejectedAt!).getTime())[0] ?? null;
```

---

## 요약

| # | 파일 | 내용 | 유효성 | 조치 |
|---|------|------|--------|------|
| 1 | types/match.ts | `MatchDirection` 미사용 | 낮음 | 무시 |
| 2 | constants/match.ts | `REQUEST_TTL_HOURS` 미사용 | 낮음 | 무시 |
| 3 | matchRequest.test.ts | `toBeCloseTo` precision 오류 | 높음 | **적용** |
| 4 | matchRequest.ts | `find()` → 최신 거절 조회 | 중간 | **적용** |
