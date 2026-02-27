# PR#16 Copilot 코드 리뷰 분석

## 개요

PR#16 (FE: 매칭 플로우 UI 구현)에 대해 GitHub Copilot이 5개 코멘트를 작성했다.
각 코멘트의 유효성을 분석하고, 적용 여부와 해결 방안을 정리한다.

---

## 코멘트 분석

### #1. getMatchButtonStyle / getFooterButtonStyle — 중복 함수

- **파일**: `UserCard.tsx:27`
- **지적**: 버튼 상태별 스타일 매핑 로직이 `UserCard`와 `ProfileDetailSheet`에 중복 정의되어 있다. 공유 헬퍼로 추출하라
- **유효성**: 높음
- **판단**: 적용

**근거**: 두 함수(`getMatchButtonStyle`, `getFooterButtonStyle`)는 동일한 switch-case 구조와 거의 같은 반환값을 가진다. 현재 `PENDING_RECEIVED`에서 `cursor-not-allowed` 누락 버그(#5 참조)도 이 중복에서 비롯되었다. `utils/matchButtonStyle.ts`로 추출하면 단일 진실 원천(single source of truth)이 확보되어 향후 스타일 변경 시 두 파일을 동시에 수정할 필요가 없어진다.

**해결**: `utils/matchButtonStyle.ts`에 공유 함수 `getMatchButtonStyle()` 추출. 두 컴포넌트에서 import하여 사용.

---

### #2. 정적 mock 타임스탬프 — 만료 위험

- **파일**: `__fixtures__/matching.ts:112`
- **지적**: SSR 안전을 위해 고정한 타임스탬프가 2026년 2~3월로 설정되어 있어, 시간이 지나면 PENDING 요청이 만료로 표시된다. 먼 미래(2099년 등)의 날짜를 사용하라
- **유효성**: 높음
- **판단**: 적용

**근거**: 지적이 정확하다. `expiresAt: '2026-02-28T12:00:00.000Z'`는 2026년 3월이 되면 과거가 되어 카운트다운이 "만료됨"으로 표시된다. 개발/데모 중에 갑자기 UI가 깨질 수 있다. PENDING 요청의 `expiresAt`은 충분히 먼 미래(2099)로, 과거 이벤트(REJECTED, EXPIRED)의 날짜는 충분히 먼 과거(2020)로 설정하면 시간 경과에 무관하게 동작한다.

**해결**: PENDING 요청의 `expiresAt`을 `2099-*`로, REJECTED/EXPIRED의 날짜를 `2020-*`로 변경.

---

### #3. createMockMatchRequests() — hydration 불일치

- **파일**: `Main.tsx:134`
- **지적**: `useState` 이니셜라이저에서 `createMockMatchRequests()`를 호출하면 서버/클라이언트에서 다른 시각 기반 값이 생성되어 hydration 불일치가 발생한다. 빈 배열 + `useEffect`로 대체하라
- **유효성**: 중간
- **판단**: 적용 (다른 방식)

**근거**: 문제 진단은 정확하다. 그러나 Copilot이 제안한 빈 배열 → `useEffect` 패턴은 초기 렌더에서 빈 상태가 잠깐 보이는 플래시가 발생한다. 더 나은 해결책은 #2에서 정적 `MOCK_REQUESTS`의 날짜를 먼 미래로 수정하고, `createMockMatchRequests()`를 제거한 뒤 정적 `MOCK_REQUESTS`를 직접 사용하는 것이다. 정적 문자열은 서버/클라이언트에서 동일하므로 hydration 안전하다.

**해결**: `createMockMatchRequests()` 삭제. `useState<MatchRequest[]>(MOCK_REQUESTS)` 직접 사용.

---

### #4. handleConfirmSend — 중복 setState

- **파일**: `RoommateListTab.tsx:139`
- **지적**: `ConfirmDialog`가 `onConfirm()` 호출 후 `onClose()`도 호출하므로, `handleConfirmSend` 내부의 `setConfirmTarget(null)`은 `onClose`와 중복이다
- **유효성**: 높음
- **판단**: 적용

**근거**: `ConfirmDialog`의 확인 버튼 핸들러를 보면:
```tsx
onClick={() => {
  onConfirm();  // → handleConfirmSend → setConfirmTarget(null) ①
  onClose();    // → () => setConfirmTarget(null) ②
}}
```
`setConfirmTarget(null)`이 두 번 호출된다. React가 배치 처리하므로 실질적 버그는 아니지만, 불필요한 중복이므로 `handleConfirmSend`에서 제거하는 것이 깔끔하다.

**해결**: `handleConfirmSend`에서 `setConfirmTarget(null)` 제거. `onClose` 콜백에 위임.

---

### #5. PENDING_RECEIVED — cursor-not-allowed 누락

- **파일**: `UserCard.tsx:44`
- **지적**: `PENDING_RECEIVED` 상태가 `clickable: false`이지만 `cursor-not-allowed` 스타일이 없어 다른 비활성 상태와 불일치한다
- **유효성**: 높음
- **판단**: 적용

**근거**: 다른 모든 `clickable: false` 상태(`PENDING_SENT`, `MATCHED`, `REJECTED_COOLDOWN` 등)에는 `cursor-not-allowed`가 있지만 `PENDING_RECEIVED`에만 누락되었다. `ProfileDetailSheet`의 `getFooterButtonStyle`에서는 이미 포함되어 있어 불일치가 명확하다. #1의 공유 헬퍼 추출로 함께 해결된다.

**해결**: #1 공유 헬퍼에서 `PENDING_RECEIVED`에 `cursor-not-allowed` 추가.

---

## 요약

| # | 파일 | 내용 | 유효성 | 조치 |
|---|------|------|--------|------|
| 1 | UserCard.tsx | 스타일 매핑 함수 중복 | 높음 | **적용** — 공유 유틸 추출 |
| 2 | matching.ts | 정적 타임스탬프 만료 위험 | 높음 | **적용** — 먼 미래/과거 날짜 |
| 3 | Main.tsx | hydration 불일치 | 중간 | **적용** — 정적 mock 직접 사용 |
| 4 | RoommateListTab.tsx | 중복 setState | 높음 | **적용** — 제거 |
| 5 | UserCard.tsx | cursor-not-allowed 누락 | 높음 | **적용** — #1에서 함께 해결 |
