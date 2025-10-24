## Points & Grade 모듈 유닛 테스트 문서

- 본 문서는 points.controller.spec.ts, points.service.spec.ts, grade.service.spec.ts, grade.util.spec.ts에 대한 테스트 대상/목(mock) 구성/시나리오/검증 포인트/커버리지를 한 곳에 정리합니다. (NestJS + Jest)

---

## 1. 테스트 대상

모듈 | 대상
-- | --
PointsController | GET /api/users/me/points
PointsService | getMyPointSummary(userId), spendPointsForOrder(userId, orderId, amount), earnPointsOnPaidOrder(orderId), revertOnCancel(orderId)
GradeService | getCurrentGrade(userId, tx?, excludeOrderId?), getEarnRate(level), getNextGradeInfo(lifetime), syncUserGrade(userId, level, tx)
grade.util | getEarnRate(level), getGradeByAmount(amount), resolveGradeByAmount(amount), getNextGradeInfo(lifetime)

---

## 2. 공통 환경 & 목(Mock)
- 테스트 프레임워크: Jest
- NestJS 테스트 헬퍼: @nestjs/testing
- 각 케이스 시작 전 jest.clearAllMocks()로 격리

- ### 2-1. Points 모듈 목

   - **PointsController**: PointsService.getMyPointSummary를 jest.fn으로 대체
   - **PointsService**:
      - PointsRepository  
         - prismaSvc.$transaction(fn) → 더미 tx 전달로 트랜잭션 경계 검증
         - getUserBasic, hasPointLog, decUserPointsIfEnough, createPointLog, getOrder, incUserPoints, getEarnedDelta
   - GradeService
      - getCurrentGrade, getEarnRate, getNextGradeInfo, syncUserGrade

- ### 2-2. Grade 모듈 목/스파이
   - **GradeService**:
      - GradeRepository
         - sumLifetime(userId, tx, excludeOrderId?)
         - saveUserGrade(userId, level, tx)

      - grade.util 함수에 jest.spyOn 사용: getEarnRate, getGradeByAmount, getNextGradeInfo

   - **grade.util**: 상수 GRADE_MAP 기반 로직에 대해 경계값·대량값·음수 방어 검증

---

## 3. PointsController 테스트 시나리오

케이스 | 요청 | 서비스 목 동작 | 기대 응답/행동 | 검증 포인트
-- | -- | -- | -- | --
GET /api/users/me/points | req.user.userId = 'user_123' | getMyPointSummary('user_123') → 요약 객체 | 서비스 결과 그대로 반환 | 정확한 userId로 1회 호출, 반환 동등성

- 반환 필드: points, gradeLevel, lifetimePurchase, earnRate, nextGrade, needToNext

---

## 4. PointsService 테스트 시나리오
### 4-1. getMyPointSummary(userId)

케이스 | 사전 조건 | 기대 결과 | 핵심 검증
-- | -- | -- | --
유저 없음 → BadRequestException | getUserBasic → null | 예외 | 예외 타입
성공 (요약 묶음 반환) | getUserBasic → { id, points } / getCurrentGrade → { lifetime, grade } / getEarnRate(grade) → rate / getNextGradeInfo(lifetime) → { next, need } | { points, gradeLevel: grade, lifetimePurchase: lifetime, earnRate: rate, nextGrade: next, needToNext: need } | 각 의존성 호출 인자와 조합 결과

### 4-2. spendPointsForOrder(userId, orderId, amount)

케이스 | 사전 조건 | 기대 결과 | 핵심 검증
-- | -- | -- | --
amount ≤ 0 → no-op | - | 트랜잭션/차감/로그 호출 없음 | $transaction 미호출
이미 SPEND_ORDER 로그 있음 → 스킵 | hasPointLog → true | 차감/로그 미수행 | decUserPointsIfEnough 미호출
포인트 부족 → BadRequestException | hasPointLog → false, decUserPointsIfEnough → false | 예외 | 실패 시 createPointLog 미호출
성공 (차감 + 로그) | hasPointLog → false, decUserPointsIfEnough → true | createPointLog('u1','o1',-amount,REASON.SPEND_ORDER,tx) | 금액 음수 로그 기록, 인자 검증

### 4-3. earnPointsOnPaidOrder(orderId)

케이스 | 사전 조건 | 기대 결과 | 핵심 검증
-- | -- | -- | --
주문 없음 → BadRequestException | getOrder → null | 예외 | 예외 타입
결제완료 아님 → no-op | status != COMPLETEDPAYMENT | 적립/로그/등급 동기화 미수행 | 관련 메서드 미호출
이미 적립 로그 있음 → 스킵 | hasPointLog → true | 적립/로그 미수행 | 미호출 확인
성공 (적립+로그+등급 동기화) | totalPrice: 12345, getCurrentGrade('u1',tx,'o1') → 'GREEN', getEarnRate('GREEN') → 0.02 | earn = floor(12345*0.02)=246 적립/로그, getCurrentGrade 재호출 후 syncUserGrade | earn 계산, 호출 순서/인자, 동기화 대상
earn ≤ 0 → 적립/로그 생략, 등급만 동기화 | totalPrice ≤ 0 등 | syncUserGrade만 호출 | 적립/로그 미호출

### 4-4. revertOnCancel(orderId)

케이스 | 사전 조건 | 기대 결과 | 핵심 검증
-- | -- | -- | --
주문 없음 → 조용히 종료 | getOrder → null | 아무 것도 하지 않음 | 관련 메서드 미호출
이미 REVERT_CANCEL 로그 있음 → 회수 스킵, 등급만 동기화 | hasPointLog(REVERT_CANCEL) → true | syncUserGrade 호출 | 회수/로그 미호출
회수 대상 있음 → 차감 + 회수 로그 + 동기화 | getEarnedDelta → 150, decUserPointsIfEnough → true | createPointLog('u1','o1',-150,REASON.REVERT_CANCEL,tx), syncUserGrade | 음수 회수 로그
포인트 부족 → BadRequestException | decUserPointsIfEnough → false | 예외 | createPointLog 미호출
earnedDelta ≤ 0 → 회수 스킵, 등급만 동기화 | getEarnedDelta → 0 | syncUserGrade 호출 | 회수/로그 미호출

---

## 5. GradeService 테스트 시나리오
### 5-1. getCurrentGrade(userId, tx?, excludeOrderId?)

케이스 | 사전 조건 | 기대 결과 | 핵심 검증
-- | -- | -- | --
기본 tx 사용 & 등급 계산 | sumLifetime(userId, repo.prismaSvc, undefined) → lifetime / getGradeByAmount(lifetime) → level | { lifetime, grade: level } | repo의 기본 tx 사용 여부, util 호출 인자
명시 tx/제외 주문 전달 | sumLifetime(userId, tx, excludeOrderId) | { lifetime, grade } | 전달 인자 정확성

### 5-2. getEarnRate(level)
- grade.util.getEarnRate(level) 위임 확인 및 동일 값 반환 검증

### 5-3. getNextGradeInfo(lifetime)
- grade.util.getNextGradeInfo(lifetime) 위임 확인 및 동일 객체 반환 검증

### 5-4. syncUserGrade(userId, level, tx)
- repo.saveUserGrade(userId, level, tx) 호출 검증

---

## 6. grade.util 테스트 시나리오
- 테스트는 GRADE_MAP을 minAmount 오름차순으로 정렬해 기대값 함수를 동적으로 계산한 뒤, 유틸 결과와 비교합니다.

### 6-1. getEarnRate(level)
- 모든 등급에 대해 GRADE_MAP[level].earnRate와 동일해야 함

### 6-2. getGradeByAmount(amount)

케이스 | 기대
-- | --
임계 경계(각 등급의 minAmount 기준 직전/정확히/직후) | 기대 등급 반환
아주 큰 금액 | 최상위 등급 반환
음수 금액 | 최소 등급으로 방어 처리

### 6-3. resolveGradeByAmount(amount)

- { level, payload }가 각각 expectedGradeByAmount(amount)와 GRADE_MAP[level]에 정확히 일치

### 6-4. getNextGradeInfo(lifetime)

케이스 | 기대
-- | --
임계 경계(직전/정확히/직후) | { next?: GradeLevel, need?: number }가 기대치와 일치
최상위 등급 이상 | 빈 객체 {} (next/need undefined)
음수 lifetime | 다음 등급 계산 가능, need는 항상 양수

## 7. 핵심 검증 포인트 요약
-** 트랜잭션 경계**: Points의 차감/적립/회수 로직은 $transaction 내부에서 tx 인자 전달로 원자성 보장.
- **중복/멱등 처리**: 사용·적립·회수 로그 존재 시 스킵하여 이중 처리 방지.
- **금액 규칙**:
   - 적립: floor(totalPrice * earnRate)
   - 사용/회수 로그: 음수 금액
   - amount ≤ 0, earn ≤ 0, earnedDelta ≤ 0 → 상태 동기화만
- **예외 정책**: 잘못된 상태/입력, 포인트 부족 등은 BadRequestException로 일관 처리.
- **등급 연동**: 적립/회수 후 현재 등급 재조회 → syncUserGrade로 사용자 등급 최신화.
- **유틸 일관성**: GRADE_MAP의 minAmount/earnRate 기준이 모든 경계 케이스에서 정확히 반영됨.

## 8. 실행 방법
- 의존성 설치
 `npm ci`

- 테스트 실행
`npx jest src/points/points.controller.spec.ts`
`npx jest src/points/points.service.spec.ts`
`npx jest src/grades/grade.service.spec.ts`
`npx jest src/grades/grade.util.spec.ts`

<img width="669" height="664" alt="스크린샷 2025-10-24 160615" src="https://github.com/user-attachments/assets/861a670f-2652-4a58-8bdb-6f7f527daeeb" />
<img width="639" height="666" alt="스크린샷 2025-10-24 160830" src="https://github.com/user-attachments/assets/fd879c55-d528-452f-9471-47eb2b1a36ed" />
