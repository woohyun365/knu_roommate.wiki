# PR #56 리뷰 결정: Button state 토큰 확장 + lifestyle/타입 계층 정리

- PR: `refactor/pr7-design-system-types -> dev`
- 리뷰 소스: codex-review
- 결정일: 2026-03-06

---

## 리뷰 요약

| # | 심각도 | 항목 | 판단 |
|---|--------|------|------|
| 1 | MEDIUM | AdditionalProfile 상수/타입 이중 정의 드리프트 위험 | 적용 |
| 2 | MEDIUM | lifestyle 정렬 상수 타입 제약 부재 | 적용 |
| 3 | LOW | Button loading `"..."` 접근성/상태 전달 약함 | 보류 |

---

## 상세 분석

### #1. [MEDIUM] AdditionalProfile 상수/타입 이중 정의 드리프트 위험

- **파일**: `types/additional-profile.ts`, `constants/additional-profile.ts`
- **지적**: `College`/`Grade`/`TempSensitivity`가 수동 유니온으로 정의되어 상수 배열과 동기화 보장 없음
- **유효성**: 유효

**판단: 적용**

**근거**:
1. PR의 목표가 "단일 출처화"인데 상수와 타입이 독립 정의 — 목표 미달성
2. 상수 배열에 값 추가 시 타입이 자동 동기화되지 않아 런타임 불일치 가능
3. `typeof CONSTANTS[number]` 패턴으로 파생하면 완전한 단일 출처 확보
4. 수정 비용 낮음 — 순환 참조 없이 구조 전환 가능

**해결**: constants/를 단일 출처로, types/는 re-export만 수행
```ts
// constants/additional-profile.ts (source of truth)
export const COLLEGES = [...] as const;
export type College = (typeof COLLEGES)[number];

// types/additional-profile.ts (re-export only)
export type { College, Grade, TempSensitivity, AdditionalProfile } from '@/constants/additional-profile';
```

### #2. [MEDIUM] lifestyle 정렬 상수 타입 제약 부재

- **파일**: `constants/lifestyle.ts:36`, `utils/matchScore.ts:27`
- **지적**: `scoreOrdered`가 `readonly string[]`를 받아 `LifestyleData` 값과 타입 연결 없음. 신규 값 누락 시 점수 0 고정
- **유효성**: 유효

**판단: 적용**

**근거**:
1. Issue #41 완료 기준 "도메인 값 추가 시 회귀 없이 빌드 통과" 직접 위배
2. `satisfies` 적용으로 잘못된 값 입력은 컴파일 타임에 차단 가능
3. 값 누락 감지는 `satisfies`만으로 불충분 — `LIFESTYLE_LABELS` 기반 완전성 테스트 추가
4. 수정 비용 무시할 수준 (1줄 수정 + 테스트 추가)

**해결**: `satisfies`로 타입 제약 + 완전성 테스트
```ts
export const BEDTIME_ORDER = ['BEFORE_22', '22_24', '24_02', 'AFTER_02'] as const
  satisfies readonly NonNullable<LifestyleData['bedtime']>[];
```

### #3. [LOW] Button loading 상태 전달 약함

- **파일**: `components/Button.tsx:50`
- **지적**: `aria-busy` 추가됐지만 시각적으로 `"..."` 텍스트만 표시
- **유효성**: 유효 (경미)

**판단: 보류**

**근거**:
1. 현재 `Button.loading`을 직접 사용하는 곳이 없음 — `StepVerification.tsx` 등은 자체 로딩 텍스트 관리
2. 스피너 컴포넌트는 디자인 시스템 결정이 선행되어야 함
3. `aria-busy` + `disabled`로 접근성/동작 최소 요건은 충족
4. Button loading prop 자동화 테스트는 추가하여 현재 동작 보장

---

## 테스트

### 자동화 테스트

**T-1. Button loading 상태 검증** (`Button.test.tsx`)

| 항목 | 내용 |
|------|------|
| 검증 | `loading=true` 시 disabled + aria-busy + 텍스트 '...' |
| 검증 | `loading=false` 시 정상 렌더링 |
| 관련 | Issue #40 완료 기준 "disabled 상태 규칙 동일" |

**T-2. lifestyle 정렬 상수 완전성** (`lifestyle.test.ts`)

| 항목 | 내용 |
|------|------|
| 검증 | `BEDTIME_ORDER`가 `LIFESTYLE_LABELS.bedtime`의 모든 키를 포함 |
| 검증 | `WAKE_ORDER`, `NOISE_ORDER`, `CLEAN_ORDER` 동일 검증 |
| 관련 | Issue #41 완료 기준 "도메인 값 추가 시 회귀 없이 빌드 통과" |

### 수동 테스트 시나리오

**T-3. Button 시각 회귀 확인**

| 항목 | 내용 |
|------|------|
| 전제 조건 | 개발 서버 실행 후 Button이 사용되는 화면 진입 |
| 조작 | primary/outline/danger/secondary 각 variant 버튼 확인 |
| 기대 결과 | 기존과 동일한 스타일링 (색상, 크기, hover, disabled 상태) |
| 관련 | PR #56 Test Plan "기존 Button 사용처 시각 회귀 확인" |

---

## 완료 기준 매칭

### Issue #40 완료 기준

| 기준 | 충족 여부 | 비고 |
|------|-----------|------|
| disabled/위험 상태 시각·동작 규칙이 화면 간 동일 | 충족 | `loading` prop으로 통일, `isDisabled = disabled \|\| loading` 패턴 (T-1 자동화 + T-3 수동) |

### Issue #41 완료 기준

| 기준 | 충족 여부 | 비고 |
|------|-----------|------|
| 도메인 값 추가 시 점수 계산/타입 계층 회귀 없이 빌드 통과 | 부분 충족 | #1, #2 수정 후 충족. `satisfies` 타입 제약 + 파생 타입 + 완전성 테스트 |

---

## 최종 결정

**조건부 Merge — 2건 수정 후 승인**

| # | 수정 항목 | 규모 |
|---|----------|------|
| 1 | AdditionalProfile 타입을 상수 기반 파생으로 전환 (constants/ 단일 출처) | S |
| 2 | lifestyle 정렬 상수에 `satisfies` 타입 제약 추가 | S |

**보류 항목:**
- Button loading 스피너 보강 → 디자인 시스템 스피너 도입 시 함께 처리
