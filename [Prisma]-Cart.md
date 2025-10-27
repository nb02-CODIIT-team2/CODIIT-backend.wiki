## 1. Cart API 문서 (기반 스키마: User, UserType)

- 이 문서는 아래 Prisma 스키마를 기반으로 작성되었습니다.

```
model Cart {
  id        String   @id @default(cuid())
  buyerId   String   @unique
  quantity  Int      @default(0)
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt

  buyer User       @relation(fields: [buyerId], references: [id], onDelete: Cascade)
  items CartItem[]
}

model CartItem {
  id        String   @id @default(cuid())
  cartId    String
  productId String
  sizeId    String
  quantity  Int
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt

  cart    Cart      @relation(fields: [cartId], references: [id], onDelete: Cascade)
  product Product   @relation(fields: [productId], references: [id], onDelete: Restrict)
  size    StockSize @relation(fields: [sizeId], references: [id], onDelete: Cascade)

  @@unique([cartId, productId, sizeId])
}
```
---
## 2. API Endpoints
### [POST] 장바구니 생성
- URL: http://localhost:3001/api/cart
- 설명: 사용자의 장바구니를 생성합니다. 이미 존재하는 경우 해당 장바구니를 반환합니다.
- 예시:
<img width="1442" height="978" alt="image" src="https://github.com/user-attachments/assets/a3956696-8704-42bb-b7a9-f2249279689b" />


### [GET] 장바구니 조회
- URL: http://localhost:3001/api/cart
- 설명: 사용자의 장바구니를 조회합니다. 장바구니가 없으면 빈 배열을 반환합니다.
- 예시:
<img width="658" height="610" alt="image" src="https://github.com/user-attachments/assets/b2849a0c-2ff2-4d08-ac3d-4b7412644fbc" />

### [PATCH] 장바구니 조회
- URL: http://localhost:3001/api/cart
- 설명: 상품을 추가하거나 수량을 수정합니다
- 예시:
<img width="656" height="605" alt="image" src="https://github.com/user-attachments/assets/84165460-03c8-45e5-a2c3-72799486f170" />

### [DELETE] 장바구니 아이템 삭제
- URL: http://localhost:3001/api/cart/{cartItemId}
- 설명: 장바구니에서 특정 아이템을 삭제합니다.
- 예시:
<img width="658" height="362" alt="image" src="https://github.com/user-attachments/assets/312ed9bb-8191-40df-957e-9f05e47ffc86" />

### [GET] 장바구니 아이템 삭제
- URL: http://localhost:3001/api/cart/{cartItemId}
- 설명: 장바구니에서 특정 아이템의 상세 정보를 조회합니다.
- 예시:
<img width="656" height="600" alt="image" src="https://github.com/user-attachments/assets/86909c89-299d-4e9c-8f0b-b950791c4db3" />
