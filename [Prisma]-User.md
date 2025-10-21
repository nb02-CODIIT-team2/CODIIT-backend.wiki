## 1. Users API 문서 (기반 스키마: User, UserType)

- 이 문서는 아래 Prisma 스키마를 기반으로 작성되었습니다.

```
model User {
  id              String   @id @default(cuid())
  name            String
  email           String   @unique
  passwordHash    String
  type            UserType @default(BUYER)
  image           String?
  points          Int      @default(0) // 현재 보유 포인트
  gradeLevel      GradeLevel @default(GREEN)
  createdAt       DateTime @default(now())
  updatedAt       DateTime @updatedAt
  deletedAt       DateTime?
  sessions        Session[]
  store           Store?   @relation("StoreOwner")
  favoriteStores  FavoriteStore[]
  notifications   Notification[]
  cart            Cart?
  orders          Order[]
  reviews         Review[]
  inquiries       Inquiry[] @relation("InquiryAuthor")
  answers         Answer[]  @relation("AnswerAuthor")
  pointLedger     PointTransaction[] // 포인트 사용/적립 내역

  @@index([type])
}

enum UserType {
  BUYER
  SELLER
}
```
---
## 2. API Endpoints
### [POST] 회원가입
- URL: http://localhost:3000/api/users
- 설명: 판매자 및 구매자 생성
- 예시:
<img width="650" height="736" alt="스크린샷 2025-10-21 103136" src="https://github.com/user-attachments/assets/a5fd112f-86e9-4736-9379-08708f1ed662" />


### [GET] 내 정보 조회
- URL: http://localhost:3000/api/users/me
- 설명: 내 정보 조회
- 예시:
<img width="648" height="715" alt="내 정보 조회n" src="https://github.com/user-attachments/assets/aa407a70-1a9e-49c4-9e7b-383e11ab0cae" />

### [PATCH] 내 정보 수정
- URL: http://localhost:3000/api/users/me
- 설명: 비밀번호 및 이미지 수정 가능
- 예시:
<img width="646" height="689" alt="내 정보 수정n" src="https://github.com/user-attachments/assets/a0c61f73-0a15-4917-9107-48af9dff03e1" />

### [GET] 관심 스토어 조회
- URL: http://localhost:3000/api/users/me/likes
- 설명: 관심 스토어로 등록한 스토어 조회 
- 예시:
<img width="649" height="598" alt="관심 스토어 조회n" src="https://github.com/user-attachments/assets/5f746ad0-aeca-4793-83ee-ecfc81deb6aa" />

### [DELETE] 회원 탈퇴
- URL: http://localhost:3000/api/delete
- 설명: 회원 탈퇴 
- 예시:
<img width="649" height="564" alt="회원탈퇴n" src="https://github.com/user-attachments/assets/0c5c75b2-6247-4574-91b0-62b9e0c89740" />

---

## 3. 참고 & 주의사항

   ### 3-1. 보안·인증
   - 모든 보호 엔드포인트는 Bearer JWT 필요. Authorization: Bearer <token>.
   - 토큰 탈취 대비 짧은 만료 + 리프레시 토큰(httpOnly, Secure) 권장.
   - 비밀번호는 BCrypt 등 강력 해시로 저장. 평문/복호화 금지.
   - 응답에 passwordHash 등 민감정보 포함 금지.
   

   ### 3-2. 권한·접근 제어
   - 기본 권한: BUYER. 판매 기능은 SELLER만 사용 가능.
   - 본인 소유 데이터만 접근(예: /users/me/*). 타 계정 접근 시 403.
   - 관리자가 아닌 한 type, points, grade, deletedAt 등 서버 제어 필드 수정 불가.
