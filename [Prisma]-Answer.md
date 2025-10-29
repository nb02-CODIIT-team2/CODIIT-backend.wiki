## 1. Review API 문서 (기반 스키마: Inquiry)

- 이 문서는 아래 Prisma 스키마를 기반으로 작성되었습니다.

```
model Answer {
  id        String   @id @default(cuid())
  content   String
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt

  userId    String
  user      User    @relation("AnswerAuthor", fields: [userId], references: [id], onDelete: Cascade)
  inquiryId String  @unique
  inquiry   Inquiry @relation(fields: [inquiryId], references: [id], onDelete: Cascade)
}

```
---
## 2. API Endpoints
### [POST] 문의 답변 등록
- URL: http://localhost:3001/api/inquiries/:inquiryId/replies
- 설명: 상품의 문의에 답변을 등록합니다. 해당 상품의 판매자인 경우만 답변 등록이 가능합니다.
- 예시:
<img width="1296" height="904" alt="image" src="https://github.com/user-attachments/assets/84edf2e4-da77-4977-9611-f0fc56bb7d23" />

### [GET] 작성한 문의 목록 조회
- URL: http://localhost:3001/api/inquiries/:replyId/replies
- 설명: 자신이 작성한 문의 목록을 조회합니다
- 예시:

### [GET] 문의 상세 조회
- URL: http://localhost:3001/api/:replyId/replies
- 설명: 자신이 작성한 문의의 상세 정보를 조회합니다
- 예시:
<img width="1296" height="904" alt="image" src="https://github.com/user-attachments/assets/114d91ab-2f1a-42db-8a85-dc923039ef86" />



### [PATCH] 문의 수정
- URL: http://localhost:3001/api/:replyId/replies
- 설명: 자신이 작성한 문의 내용을 수정합니다. 이미 답변이 작성된 경우 수정이 불가합니다.
- 예시:
<img width="1296" height="904" alt="image" src="https://github.com/user-attachments/assets/4270e074-0483-4375-97a5-fbf9fdec5c28" />


### [DELETE] 문의 삭제
- URL: http://localhost:3001/api/:replyId/replies
- 설명: 자신이 작성한 문의를 삭제합니다.
- 예시:
<img width="1296" height="904" alt="image" src="https://github.com/user-attachments/assets/d7d56d45-06af-49d0-8f26-efd23c88efbf" />

