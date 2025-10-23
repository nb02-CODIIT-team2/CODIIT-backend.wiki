## 1. Session API 문서 (기반 스키마: User, UserType)

- 이 문서는 아래 Prisma 스키마를 기반으로 작성되었습니다.

```
model Session {
  id           String   @id @default(cuid())
  userId       String
  refreshToken String   @unique
  expiresAt    DateTime
  createdAt    DateTime @default(now())

  user User @relation(fields: [userId], references: [id], onDelete: Cascade)

  @@index([expiresAt])
}
```
- 운영 전제: 액세스 토큰(JWT, 단명) + 리프레시 토큰(세션 저장소, 장명/회전)
---

## 2. API Endpoints
### [POST] 로그인
- URL: http://localhost:3000/api/auth/login
- 설명: 로그인 → 액세스/리프레시 발급(+세션 생성)
- 예시:
<img width="648" height="768" alt="로그인n" src="https://github.com/user-attachments/assets/05f94b8c-2b94-498b-a11d-4a4cb3b616a6" />

### [POST] 토큰 재발급
- URL: http://localhost:3000/api/auth/refresh
- 설명: 리프레시 토큰으로 액세스 재발급(토큰 회전)
- 예시:
<img width="652" height="755" alt="리프레쉬토큰n" src="https://github.com/user-attachments/assets/b658f6c2-d8db-4985-9f5d-819158b21087" />

### [POST] 로그아웃
- URL: http://localhost:3000/api/auth/logout
- 설명: 현재 세션 로그아웃(세션 1건 폐기)
- 예시:
<img width="646" height="581" alt="로그아웃n" src="https://github.com/user-attachments/assets/9bb9f947-b46c-4fc2-b801-7c8bd02a8fa5" />

---

## 3. 참고 & 주의사항
### 3-1. 보안
   - refreshToken은 DB에 해시 형태로 저장, 평문 저장 금지.
   - HttpOnly + Secure 쿠키로 전달하여 JS 접근 차단 및 HTTPS 환경 강제.
   - 액세스 토큰은 짧은 만료(예: 1시간), 리프레시는 장기(예: 7~30일) 권장.
   - 리프레시 토큰 회전(Rotation) 적용 시, 이전 토큰은 즉시 무효화.
   - 재사용 감지(Replay Detection) 발생 시 전체 세션 폐기 및 사용자 재로그인 요구.

### 3-2. 쿠키 설정
   - 교차 도메인(SPA 분리형): SameSite=None + Secure=true 필수.
   - 단일 도메인: 기본 SameSite=Lax, 필요 시 Strict.
   - 삭제 시에도 동일한 domain, path, sameSite, secure 옵션 유지.

### 3-3. 세션 관리
   - expiresAt 인덱스로 주기적 만료 세션 정리(배치/크론).
   - 사용자 삭제 시 관련 세션 자동 삭제(onDelete: Cascade).