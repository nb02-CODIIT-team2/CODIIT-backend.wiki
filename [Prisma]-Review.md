## 1. Review API 문서 (기반 스키마: Review)

- 이 문서는 아래 Prisma 스키마를 기반으로 작성되었습니다.

```
model Review {
  id        String   @id @default(cuid())
  content   String
  rating    Int
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt

  userId    String
  user      User    @relation(fields: [userId], references: [id], onDelete: Cascade)
  productId String
  product   Product @relation(fields: [productId], references: [id], onDelete: Cascade)
}
```
---
## 2. API Endpoints
### [POST] 리뷰 등록
- URL: http://localhost:3001/api/product/:productId/reviews
- 설명: 상품에 대한 사용자의 리뷰를 등록합니다. 이미 리뷰를 작성한 경우 작성이 불가합니다.
- 예시:
<img width="1108" height="730" alt="리뷰 등록 api" src="https://github.com/user-attachments/assets/79b8513c-4092-4799-8b8f-5fff4035f33e" />


### [GET] 리뷰 목록 조회
- URL: http://localhost:3001/api/product/:productId/reviews
- 설명: 상품과 페이지 정보에 맞는 리뷰 목록을 조회합니다.
- 예시:
<img width="1108" height="735" alt="리뷰 전체 조회 api" src="https://github.com/user-attachments/assets/7d1d88cb-bb6e-486d-aefc-cce8194d0bc0" />

### [GET] 리뷰 상세 조회
- URL: http://localhost:3001/api/review/:reviewId
- 설명: 리뷰의 상세 내용을 조회합니다.
- 예시:
<img width="1110" height="719" alt="리뷰 상세 조회 api" src="https://github.com/user-attachments/assets/2518b878-8f94-47fb-bf7b-5bdaad2132ac" />


### [PATCH] 리뷰 수정
- URL: http://localhost:3001/api/review/:reviewId
- 설명: 리뷰의 평점 또는 리뷰 내용을 수정합니다.
- 예시:
<img width="1110" height="729" alt="리뷰 수정 api" src="https://github.com/user-attachments/assets/2b4e04a9-52d0-4a08-a5e2-e5186cb0c120" />

### [DELETE] 리뷰 삭제
- URL: http://localhost:3001/api/review/:reviewId
- 설명: 장바구니에서 특정 아이템을 삭제합니다.
- 예시:
<img width="1105" height="724" alt="리뷰 삭제 api" src="https://github.com/user-attachments/assets/73e3d78a-06b3-4dab-ab09-24a48cbdbe6c" />

