## 1. Review API 문서 (기반 스키마: Inquiry)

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


### [GET] 문의 상세 조회
- URL: http://localhost:3001/api/inquiries/:inquiryId
- 설명: 자신이 작성한 문의의 상세 정보를 조회합니다
- 예시:


### [PATCH] 문의 수정
- URL: http://localhost:3001/api/inquiries/:inquiryId
- 설명: 자신이 작성한 문의 내용을 수정합니다. 이미 답변이 작성된 경우 수정이 불가합니다.
- 예시:


### [DELETE] 문의 삭제
- URL: http://localhost:3001/api/inquiries/:inquiryId
- 설명: 자신이 작성한 문의를 삭제합니다.
- 예시:

