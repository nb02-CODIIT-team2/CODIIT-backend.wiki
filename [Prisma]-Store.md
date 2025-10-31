## 1. Store API 문서 (기반 스키마: Store)

- 이 문서는 아래 Prisma 스키마를 기반으로 작성되었습니다.

```
model Store {
  id            String   @id @default(cuid())
  name          String
  address       String
  detailAddress String
  phoneNumber   String
  content       String
  image         String?
  createdAt     DateTime @default(now())
  updatedAt     DateTime @updatedAt

  sellerId String @unique
  seller   User   @relation("StoreOwner", fields: [sellerId], references: [id], onDelete: Cascade)

  favorites    FavoriteStore[]
  Product      Product[]
  Order        Order[]
  Notification Notification[]
}

model FavoriteStore {
  id        String   @id @default(cuid())
  storeId   String
  userId    String
  createdAt DateTime @default(now())

  user  User  @relation(fields: [userId], references: [id], onDelete: Cascade)
  store Store @relation(fields: [storeId], references: [id], onDelete: Cascade)

  @@unique([userId, storeId])
  @@index([storeId])
  @@index([userId])
}

```
---
## 2. API Endpoints
### [POST] 새 스토어 등록
- URL: http://localhost:3000/api/stores
- 설명: 판매자가 자신의 스토어를 등록합니다. (1개만 가능)
- 예시:
<img width="827" height="480" alt="스크린샷 2025-10-31 오전 9 55 08" src="https://github.com/user-attachments/assets/6fb16031-178d-4503-b600-b39eb6c2c7cd" />

### [PATCH] 스토어 수정
- URL: http://localhost:3000/api/stores/:storeId
- 설명: 판매자가 자신의 스토어 정보를 수정합니다.
- 예시:
<img width="831" height="459" alt="스크린샷 2025-10-31 오전 9 57 09" src="https://github.com/user-attachments/assets/275ab164-8d7b-4d84-82fb-2fa2c06d7492" />

### [GET] 스토어 상세 조회
- URL: http://localhost:3000/api/stores/:storeId
- 설명: 등록된 상품을 통해서 스토어를 상세 조회할 수 있습니다.
- 예시:
<img width="831" height="453" alt="스크린샷 2025-10-31 오전 9 58 43" src="https://github.com/user-attachments/assets/562764a0-2db6-4a21-9bb3-6c509355aa5f" />

### [GET] 내 스토어 상세 조회
- URL: http://localhost:3000/api/stores/detail/my
- 설명: 판매자의 스토어 상세 조회 입니다.(내 스토어 관리자 페이지)
- 예시:
<img width="834" height="500" alt="스크린샷 2025-10-31 오전 9 59 12" src="https://github.com/user-attachments/assets/de9871fb-7d68-4a0c-9a44-b17c4728a417" />

### [GET] 내 스토어 등록 상품 조회
- URL: http://localhost:3000/api/stores/detail/my/product
- 설명: 판매자가 자신의 스토어에 등록된 상품을 조회합니다.
- 예시:
<img width="832" height="580" alt="스크린샷 2025-10-31 오전 9 59 57" src="https://github.com/user-attachments/assets/ef14a351-98a1-4bce-984f-79d2978d314b" />

### [POST] 관심 스토어 등록
- URL: http://localhost:3000/api/stores/:storeId/favorite
- 설명: 스토어의 하트 버튼을 클릭하여 관심 스토어 등록을 합니다. 
- 예시:
<img width="831" height="472" alt="스크린샷 2025-10-31 오전 10 00 20" src="https://github.com/user-attachments/assets/0e3b5f47-5fd8-46ac-8937-a446d149216c" />

### [DELETE] 관심 스토어 등록 해제
- URL: http://localhost:3001/api/stores/:storeId/favorite
- 설명: 스토어의 하트 버튼을 클릭하여 관심 스토어 등록을 해제 합니다.
- 예시:
<img width="829" height="456" alt="스크린샷 2025-10-31 오전 10 00 42" src="https://github.com/user-attachments/assets/3c4555c7-53ff-4537-bc0e-efc1ff6deba0" />