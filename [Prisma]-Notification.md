## 1. Notification API 문서 (기반 스키마: Notification)

- 이 문서는 아래 Prisma 스키마를 기반으로 작성되었습니다.

```
model Notification {
  id      String           @id @default(cuid())
  userId  String
  type    NotificationType
  title   String?
  message String

  productId String?
  inquiryId String?
  orderId   String?
  storeId   String?

  isRead    Boolean   @default(false)
  readAt    DateTime?
  createdAt DateTime  @default(now())
  updatedAt DateTime  @updatedAt

  user    User     @relation(fields: [userId], references: [id], onDelete: Cascade)
  product Product? @relation(fields: [productId], references: [id], onDelete: SetNull)
  inquiry Inquiry? @relation(fields: [inquiryId], references: [id], onDelete: SetNull)
  order   Order?   @relation(fields: [orderId], references: [id], onDelete: SetNull)
  store   Store?   @relation(fields: [storeId], references: [id], onDelete: SetNull)

  @@unique([userId, type, productId, inquiryId, orderId, storeId])
  @@index([userId, isRead, createdAt])
  @@index([type])
  @@index([productId])
  @@index([inquiryId])
  @@index([orderId])
  @@index([storeId])
}

enum NotificationType {
  OUT_OF_STOCK_CART
  OUT_OF_STOCK_ORDER
  OUT_OF_STOCK_SELLER
  NEW_INQUIRY
  INQUIRY_ANSWERED
  SYSTEM
}

```
---
## 2. API Endpoints
### [GET] 실시간 알람 SSE
- URL: http://localhost:3000/api/notifications/sse
- 설명: 30초마다 실시간 알람을 SSE로 전송합니다.
- 예시:
<img width="1158" height="581" alt="스크린샷 2025-10-31 오전 10 11 37" src="https://github.com/user-attachments/assets/86bc47ab-65e6-449e-a704-72aaec75375e" />

### [GET] 알람 조회(UserType에 따른 알람 조회)
- URL: http://localhost:3000/api/notifications
- 설명: 유저 타입에 따라 알람을 조회합니다.
- 예시:
<img width="1159" height="579" alt="스크린샷 2025-10-31 오전 10 10 47" src="https://github.com/user-attachments/assets/58aab803-0cf9-4d59-bc87-e40fd310a730" />

### [PATCH] 알람 읽음 처리
- URL: http://localhost:3000/api/notifications/:alarmId/check
- 설명: 알람을 읽음 처리 합니다.
- 예시:
<img width="1161" height="320" alt="스크린샷 2025-10-31 오전 10 12 25" src="https://github.com/user-attachments/assets/797ea409-f828-49f4-bd9e-3197000eefd9" />

