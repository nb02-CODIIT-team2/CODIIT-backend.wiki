# 🛍️ [Prisma] Product API

## 📘 개요
상품 등록, 수정, 조회, 삭제 기능을 제공하는 API입니다.
## 1. Product API 문서 (기반 스키마: Product, Stock, Category)

- 이 문서는 아래 **Prisma 스키마**를 기반으로 작성되었습니다.

```prisma
model Product {
  id                 String      @id @default(cuid())
  storeId            String
  name               String
  content            String?
  image              String?
  price              Int
  discountRate       Int?
  discountPrice      Int?
  discountStartTime  DateTime?
  discountEndTime    DateTime?
  createdAt          DateTime    @default(now())
  updatedAt          DateTime    @updatedAt
  deletedAt          DateTime?
  categoryId         String?
  stocks             Stock[]
  store              Store       @relation(fields: [storeId], references: [id])
  category           Category?   @relation(fields: [categoryId], references: [id])
  inquiries          Inquiry[]
  reviews            Review[]
  orderItems         OrderItem[]
}

model Stock {
  id         String   @id @default(cuid())
  productId  String
  sizeId     String
  quantity   Int
  product    Product  @relation(fields: [productId], references: [id])
}

model Category {
  id         String   @id @default(cuid())
  name       String   @unique
  type       CategoryType
  products   Product[]
}

enum CategoryType {
  TOP
  BOTTOM
  SHOES
  ACC
}
```
## 2. API Endpoints

### [POST] 상품 등록  
- **URL:** `http://localhost:3000/api/products`  
- **설명:** 판매자가 자신의 스토어에 상품을 등록합니다.  
- **요청 예시:**  


---

### [PATCH] 상품 수정  
- **URL:** `http://localhost:3000/api/products/:id`  
- **설명:** 등록된 상품 정보를 수정합니다. (가격, 이미지, 할인율 등)  
- **요청 예시:**  


---

### [DELETE] 상품 삭제  
- **URL:** `http://localhost:3000/api/products/:id`  
- **설명:** 판매자가 자신의 상품을 삭제합니다.  
- **요청 예시:**  

---

### [GET] 상품 목록 조회  
- **URL:** `http://localhost:3000/api/products`  
- **설명:** 전체 상품 목록을 조회합니다. (카테고리, 검색어, 페이지네이션 필터 지원)  
- **요청 예시:**  


---

### [GET] 상품 상세 조회  
- **URL:** `http://localhost:3000/api/products/:id`  
- **설명:** 단일 상품의 상세 정보를 조회합니다.  
- **응답 예시:**  


---

## 3. 참고 & 주의사항

### 3-1. 권한 및 접근 제어
- **등록/수정/삭제:** `SELLER` 전용 (본인 스토어 상품만 가능)  
- **조회:** `ALL` 접근 가능  
- 본인 소유 상품이 아닐 경우 `403 Forbidden` 응답  
- 삭제 시 `deletedAt` 필드만 업데이트되는 **소프트 삭제(Soft Delete)** 처리  

---

### 3-2. 비즈니스 로직
- **할인 계산 로직**
  ```ts
  if (discountRate) {
    discountPrice = Math.floor(price - (price * discountRate) / 100);
  }
