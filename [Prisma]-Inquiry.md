## 1. Inquiry API 문서 (기반 스키마: Inquiry)

- 이 문서는 아래 Prisma 스키마를 기반으로 작성되었습니다.

```
enum AnswerStatus {
  WaitingAnswer
  CompletedAnswer
}

model Inquiry {
  id        String       @id @default(cuid())
  title     String
  content   String
  status    AnswerStatus @default(WaitingAnswer)
  isSecret  Boolean      @default(false)
  createdAt DateTime     @default(now())
  updatedAt DateTime     @updatedAt

  userId       String
  user         User           @relation("InquiryAuthor", fields: [userId], references: [id], onDelete: Cascade)
  productId    String
  product      Product        @relation(fields: [productId], references: [id], onDelete: Cascade)
  reply        Answer?
  Notification Notification[]
}
```
---
## 2. API Endpoints
### [GET] 작성한 문의 목록 조회
- URL: http://localhost:3001/api/inquiries
- 설명: 자신이 작성한 문의 목록을 조회합니다
- 예시:
<img width="1296" height="904" alt="image" src="https://github.com/user-attachments/assets/68c3bf92-bf67-4125-88fc-83cdffc5a77f" />


### [GET] 문의 상세 조회
- URL: http://localhost:3001/api/inquiries/:inquiryId
- 설명: 자신이 작성한 문의의 상세 정보를 조회합니다
- 예시:
<img width="1296" height="904" alt="image" src="https://github.com/user-attachments/assets/6a7f9917-f604-4f43-bdd1-2d2b9cc8194f" />


### [PATCH] 문의 수정
- URL: http://localhost:3001/api/inquiries/:inquiryId
- 설명: 자신이 작성한 문의 내용을 수정합니다. 이미 답변이 작성된 경우 수정이 불가합니다.
- 예시:
<img width="1296" height="904" alt="image" src="https://github.com/user-attachments/assets/95d36b31-3611-4052-8e0d-d3b4be2bdc46" />


### [DELETE] 문의 삭제
- URL: http://localhost:3001/api/inquiries/:inquiryId
- 설명: 자신이 작성한 문의를 삭제합니다.
- 예시:
<img width="1296" height="904" alt="image" src="https://github.com/user-attachments/assets/f5f50ade-6121-44b0-9507-2b953097699a" />

