# 🧪 Review 모듈 유닛 테스트 문서

## 📘 개요
리뷰(Review) 모듈의 유닛 테스트는 **구매자만 리뷰를 작성할 수 있고**, **작성자 본인만 수정/삭제할 수 있도록 권한을 검증**합니다.  
테스트를 통해 **컨트롤러와 서비스 계층의 입력·출력, 예외 처리, 비즈니스 로직이 정상적으로 동작하는지** 확인합니다.

---

## 🧩 테스트 대상

### **ReviewController**
- 리뷰 **생성, 조회, 수정, 삭제 API**의 요청/응답 및 예외 처리 검증

### **ReviewService**
- **구매 여부**, **중복 리뷰 방지**, **권한 체크** 등 핵심 비즈니스 로직 검증

---

## ⚙️ 테스트 환경
- **테스트 프레임워크:** Jest  
- **Nest TestingModule** 사용  
- 각 테스트마다 `jest.clearAllMocks()`로 독립성 유지  
  - (*테스트 코드에 명시적으로 `clearAllMocks`는 없으나, `beforeEach`에서 Mock 객체가 재생성되므로 독립성 보장됨*)  
- 외부 의존성(`Repository`, `Guard`, `Service`)은 모두 **Mock 객체**로 대체  

---

## 🧾 주요 테스트 시나리오

### 1️⃣ 리뷰 생성
**성공**
- 구매한 상품에 대한 리뷰를 작성하면 정상 생성  
- `createReview(userId, productId, rating, content)` 호출 확인  

**실패**
- 구매하지 않은 상품 → `UnauthorizedException`  
- 이미 작성된 리뷰가 존재 → `UnauthorizedException`  

```
// 정상적인 리뷰 생성
const createDto = { userId, productId, rating: 5, content: 'Great product!' };
const mockOrder = { id: 'order-1', userId };
const mockResult = { id: reviewId, ...createDto };

repository.findOrderByCondition.mockResolvedValue(mockOrder as any);
repository.findReviewByCondition.mockResolvedValue(null);
repository.createReview.mockResolvedValue(mockResult as any);

const result = await service.createReview(createDto);

expect(repository.findOrderByCondition).toHaveBeenCalledWith(userId, productId);
expect(repository.findReviewByCondition).toHaveBeenCalledWith(userId, productId);
expect(repository.createReview).toHaveBeenCalledWith(userId, productId, 5, 'Great product!');
expect(result).toBe(mockResult);

// 구매하지 않은 상품에 리뷰 작성 시 에러
repository.findOrderByCondition.mockResolvedValue(null);
await expect(service.createReview(createDto)).rejects.toThrow(
  new UnauthorizedException('해당 상품을 구매한 사용자만 리뷰를 작성할 수 있습니다.'),
);

// 이미 리뷰 작성한 상품에 재작성 시 에러
repository.findOrderByCondition.mockResolvedValue(mockOrder as any);
repository.findReviewByCondition.mockResolvedValue({ id: 'existing-review', userId, productId } as any);
await expect(service.createReview(createDto)).rejects.toThrow(
  new UnauthorizedException('이미 리뷰를 작성한 상품입니다.'),
);
```

---

### 2️⃣ 리뷰 목록 조회
**성공**
- 특정 상품의 리뷰 목록을 정상 반환  
- 쿼리 파라미터(`limit`, `page`) 파싱 및 기본값 검증  

**실패**
- 존재하지 않는 상품 → `NotFoundException`  

```
// 정상적인 상품별 리뷰 목록 조회
const query = { limit: 10, page: 1 };
const mockProduct = { id: productId, name: 'Test Product' };
const mockReviews = [{ id: 'r1', rating: 5 }, { id: 'r2', rating: 4 }];

repository.findProductById.mockResolvedValue(mockProduct as any);
repository.findAllByProductId.mockResolvedValue(mockReviews as any);

const result = await service.findAllByProductId(productId, query);

expect(repository.findProductById).toHaveBeenCalledWith(productId);
expect(repository.findAllByProductId).toHaveBeenCalledWith(productId, query);
expect(result).toBe(mockReviews);

// 존재하지 않는 상품 조회 시 에러
repository.findProductById.mockResolvedValue(null);
await expect(service.findAllByProductId(productId, query)).rejects.toThrow(
  new NotFoundException('요청한 리소스를 찾을 수 없습니다.'),
);
```
---

### 3️⃣ 리뷰 단건 조회
**성공**
- 본인 리뷰를 정상적으로 조회  

**실패**
- 존재하지 않는 리뷰 → `NotFoundException`  
- 다른 사용자의 리뷰 접근 → `UnauthorizedException` 
```
// 정상적인 리뷰 단건 조회
const mockReview = { id: reviewId, userId, rating: 5 };
repository.findReviewById.mockResolvedValue(mockReview as any);

const result = await service.findReviewById(userId, reviewId);

expect(repository.findReviewById).toHaveBeenCalledWith(reviewId);
expect(result).toBe(mockReview);

// 존재하지 않는 리뷰 조회 시 에러
repository.findReviewById.mockResolvedValue(null);
await expect(service.findReviewById(userId, reviewId)).rejects.toThrow(
  new NotFoundException('요청한 리소스를 찾을 수 없습니다.'),
);

// 다른 사용자 리뷰 조회 시 에러
repository.findReviewById.mockResolvedValue({ id: reviewId, userId: 'other-user', rating: 5 } as any);
await expect(service.findReviewById(userId, reviewId)).rejects.toThrow(
  new UnauthorizedException('인증이 필요합니다.'),
);
```

---

### 4️⃣ 리뷰 수정
**성공**
- 본인 리뷰를 정상 수정  
- 일부 필드만 변경도 가능  

**실패**
- 존재하지 않는 리뷰 → `NotFoundException` (*서비스 레벨에서만 검증, 컨트롤러에서는 권한 에러만 테스트됨*)  
- 타인 리뷰 수정 → `UnauthorizedException`  

```
// 정상적인 리뷰 수정
const updateDto = { rating: 4, content: 'Updated content' };
const existingReview = { id: reviewId, userId, rating: 5, content: 'Old content' };
const updatedReview = { ...existingReview, ...updateDto };

repository.findReviewById.mockResolvedValue(existingReview as any);
repository.updateReview.mockResolvedValue(updatedReview as any);

const result = await service.updateReview(userId, reviewId, updateDto);

expect(repository.findReviewById).toHaveBeenCalledWith(reviewId);
expect(repository.updateReview).toHaveBeenCalledWith(reviewId, updatedReview);
expect(result).toBe(updatedReview);

// 부분 수정 - rating만 업데이트
const partialUpdateDto = { rating: 4 };
const expectedUpdate = { ...existingReview, rating: 4 };

repository.updateReview.mockResolvedValue(expectedUpdate as any);
await service.updateReview(userId, reviewId, partialUpdateDto);
expect(repository.updateReview).toHaveBeenCalledWith(reviewId, expectedUpdate);

// 다른 사용자 리뷰 수정 시도 시 에러
repository.findReviewById.mockResolvedValue({ id: reviewId, userId: 'other-user', rating: 5 } as any);
await expect(service.updateReview(userId, reviewId, updateDto)).rejects.toThrow(
  new UnauthorizedException('인증이 필요합니다.'),
);
```
---

### 5️⃣ 리뷰 삭제
**성공**
- 본인 리뷰 정상 삭제  

**실패**
- 존재하지 않는 리뷰 삭제 → `NotFoundException`  
- 타인 리뷰 삭제 → `UnauthorizedException`  

```
// 정상적인 리뷰 삭제
const existingReview = { id: reviewId, userId, rating: 5 };
const deleteResult = { id: reviewId, content: 'Deleted' };

repository.findReviewById.mockResolvedValue(existingReview as any);
repository.deleteReview.mockResolvedValue(deleteResult as any);

const result = await service.deleteReview(userId, reviewId);

expect(repository.findReviewById).toHaveBeenCalledWith(reviewId);
expect(repository.deleteReview).toHaveBeenCalledWith(reviewId);
expect(result).toBe(deleteResult);

// 존재하지 않는 리뷰 삭제 시 에러
repository.findReviewById.mockResolvedValue(null);
await expect(service.deleteReview(userId, reviewId)).rejects.toThrow(
  new NotFoundException('요청한 리소스를 찾을 수 없습니다.'),
);

// 다른 사용자 리뷰 삭제 시도 시 에러
repository.findReviewById.mockResolvedValue({ id: reviewId, userId: 'other-user', rating: 5 } as any);
await expect(service.deleteReview(userId, reviewId)).rejects.toThrow(
  new UnauthorizedException('인증이 필요합니다.'),
);
```
---

## 🧱 테스트 코드 구조
- Jest 기반으로 **컨트롤러/서비스 각각 독립 테스트**  
- **Mock Repository, Mock Service**를 통해 외부 의존성 제거  
- 각 메서드별로 **성공/실패 케이스를 분리하여 검증**  
- 예외 발생 시 **정확한 Exception 타입 및 메시지** 확인  

---

## 🔍 검증 포인트 요약
| 구분 | 검증 항목 |
|------|------------|
| **권한 검증** | 구매자만 생성, 본인만 수정/삭제 가능 |
| **예외 처리** | `Unauthorized` / `NotFound` 케이스 완전 커버 |
| **입력 위임 정확성** | 컨트롤러 → 서비스 호출 시 인자 검증 |
| **반환 모델 일관성** | 서비스 결과를 API 응답 포맷으로 전달 (별도 변환 함수 없음) |
| **테스트 독립성** | 각 테스트 간 상태 공유 없음 (Mock 객체 재생성) |

---

## ✅ 결론
Review 모듈의 유닛 테스트는  
- **구매 여부**, **리뷰 중복**, **권한 처리** 등 핵심 로직을 사전에 검증하고,  
- **예외 케이스를 명확히 테스트**하여  
실제 서비스 운영 중 발생할 수 있는 오류를 방지하는 역할을 합니다.

테스트는 **신규 기능 추가 및 리팩토링 시 안정성을 보장**하며,  
**핵심 도메인 로직에 대한 회귀 테스트(Regression Test)** 기반을 제공합니다.