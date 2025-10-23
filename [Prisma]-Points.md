## 1. Points API 문서 (기반 스키마: PointTransaction)

- 이 문서는 아래 Prisma 스키마를 기반으로 작성되었습니다.
```
model PointTransaction {
  id        String   @id @default(cuid())
  userId    String
  delta     Int
  reason    String
  orderId   String?
  createdAt DateTime @default(now())

  user  User   @relation(fields: [userId], references: [id], onDelete: Cascade)
  order Order? @relation(fields: [orderId], references: [id], onDelete: SetNull)

  @@index([orderId])
}
```
---

## 2. API Endpoints
### [GET] 내 포인트 조회
- URL: http://localhost:3000/api/users/me/points
- 설명: 내 포인트 및 등급 조회
- 예시:
<img width="648" height="605" alt="포인트 조회" src="https://github.com/user-attachments/assets/bf659ed8-40c4-4f5e-9cff-449cf2026701" />

---

## 3. 참고 & 주의사항 (운영 가이드)
- 멱등성 필수: 주문 이벤트 적용 시 orderId + idempotencyKey로 중복 적립/차감 방지.
- 잔액 일관성: 트랜잭션으로 처리하고, 동시에 사용자 points 캐시 필드를 업데이트(또는 조회 시 합계 산출).
- 보안: 본인만 조회 가능(로그인 해야 조회 가능)