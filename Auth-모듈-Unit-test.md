## Auth 모듈 유닛 테스트 문서
- 본 문서는 auth.controller.spec.ts와 auth.service.spec.ts의 테스트 목적, 시나리오, 목(mock) 구성, 검증 포인트를 정리합니다. (NestJS + Jest 기반)

---

## 1. 테스트 대상
- ### 컨트롤러: AuthController
   - 엔드포인트: POST /login, POST /refresh, POST /logout

- ### 서비스: AuthService
   - 공개 메서드: login(email, password), refresh(refreshToken), logout(userId)

---

## 2. 공통 환경 & 목(Mock)
- ### 공통 설정
   - 테스트 프레임워크: Jest
   - Nest 테스트 헬퍼: @nestjs/testing (Test.createTestingModule)
   - jest.clearAllMocks()로 케이스 간 상호 영향 제거

- ### 외부/유틸 목 처리
   - cookie.util (컨트롤러 테스트)
      - setRefreshCookie(res, token): jest.fn
      - clearRefreshCookie(res): jest.fn
      - REFRESH_COOKIE_NAME = 'rt'

   - PrismaService (서비스 테스트)
      - user.findUnique({ where: { email | id } })
      - session.create({ data })
      - session.findUnique({ where: { refreshToken } })
      - session.update({ where: { refreshToken }, data })
      - session.delete({ where: { refreshToken } })
      - session.deleteMany({ where: { userId } })
      - 모두 jest.fn으로 목 구성

   - JwtService (서비스 테스트)
      - signAsync(payload): jest.fn → 'signed.access' 반환

   - bcrypt (서비스 테스트)
      - compare(plain, hash) → 해시가 hashed:${plain}와 일치하면 true
      - hash(plain) → hashed:${plain} 반환
      - 간단한 동작 규칙으로 jest.fn 대체

   - 환경변수 (서비스 테스트)
      - JWT_SECRET = 'secret'
      - JWT_EXPIRES_IN = '1h'
      - REFRESH_EXPIRES_DAYS = '7'

---
## 3. AuthController 테스트 시나리오

케이스 | 입력 | 목 동작 | 기대 동작 | 검증 포인트
-- | -- | -- | -- | --
POST /login 성공 | LoginDto { email:'e', password:'p' } | AuthService.login → { user, accessToken:'at', refreshToken:'rtok' } | setRefreshCookie(res, 'rtok') 호출 후 { user, accessToken:'at' } 반환 | 서비스 호출 인자 정확성, 쿠키 설정 호출, 응답 필드
POST /refresh 쿠키 없음 | cookies = {} | - | 예외 throw | 'Refresh token cookie missing' 메시지로 reject
POST /refresh 성공 | cookies = { rt:'oldRT' } | AuthService.refresh('oldRT') → { accessToken:'newAT', refreshToken:'newRT' } | setRefreshCookie(res,'newRT') 후 { accessToken:'newAT' } 반환 | 서비스 호출 인자, 쿠키 재설정, 응답 필드
POST /logout 성공 | req.user.userId = 'u1' | AuthService.logout('u1') → { message:'성공적으로 로그아웃되었습니다.' } | clearRefreshCookie(res) 호출, 동일 메시지 반환 | 서비스 호출 인자, 쿠키 삭제 호출, 응답 메시지

- 헬퍼
   - makeRes() : Response 목 (cookie, clearCookie)
   - makeCookieReq(rt?) : RequestWithCookies 목
   - makeUserReq(userId) : RequestWithUser 목

---
## 4. AuthService 테스트 시나리오
- ### login(email, password)

케이스 | DB 유저 | 비밀번호 | 기대 결과 | 검증 포인트
-- | -- | -- | -- | --
이메일 없음 → Unauthorized | findUnique → null | - | UnauthorizedException | 예외 타입
비밀번호 불일치 → Unauthorized | findUnique → 유저(해시가 다른 값) | 입력: password123! | UnauthorizedException | 예외 타입
성공 → AT/RT 발급 + 세션 저장 | findUnique → 유저(해시 일치) | 입력: password123! | { user, accessToken:'signed.access', refreshToken: <string> } | jwt.signAsync 1회 호출, session.create 1회 호출, create.data의 userId, refreshToken, expiresAt 타입 검증

- ### refresh(refreshToken)

케이스 | 세션 | 유저 | 기대 결과 | 검증 포인트
-- | -- | -- | -- | --
세션 없음/만료 → Unauthorized | findUnique → null | - | UnauthorizedException | 예외 타입
유저 없음 → 세션 삭제 후 Unauthorized | 세션 존재(미만료) | user.findUnique → null | UnauthorizedException | session.delete({ where: { refreshToken } }) 호출 확인
성공 → RT 로테이션 + AT 재발급 | 세션 존재(미만료) | 유저 존재 | { accessToken:'signed.access', refreshToken: <string> } | session.update 호출 1회, where.refreshToken = 입력 RT, data.refreshToken/data.expiresAt 타입, jwt.signAsync 1회
세션 만료 → Unauthorized | 세션 존재(만료) | - | UnauthorizedException | 예외 타입

- ### logout(userId)

케이스 | 입력 | 기대 결과 | 검증 포인트
-- | -- | -- | --
세션 삭제 | 'u1' | { message:'성공적으로 로그아웃되었습니다.' } | session.deleteMany({ where: { userId:'u1' } }) 호출 및 결과 메시지

---
## 5. 주요 검증 포인트 정리
- **AccessToken 발급**: JwtService.signAsync가 1회 호출됨을 보장
- **RefreshToken 수명 관리**: REFRESH_EXPIRES_DAYS 기반 expiresAt: Date 저장/갱신 확인
- **RT 로테이션**: refresh() 성공 시 session.update로 기존 RT → 새 RT로 교체
- **세션 정합성**:
   - 유저 미존재 시 해당 RT 세션 즉시 삭제
   - 로그아웃 시 deleteMany로 사용자의 모든 세션 제거
- **쿠키 I/O (컨트롤러)**:
   - 로그인/리프레시 시 setRefreshCookie 호출
   - 로그아웃 시 clearRefreshCookie 호출
- **에러 흐름**:
   - 쿠키 미존재, 세션 없음/만료, 유저 없음 → 일관된 UnauthorizedException 처리

## 6. 실행방법
- 의존성 설치
`npm ci`
- 테스트 실행
`npx jest src/auth/auth.controller.spec.ts`
`npx jest src/auth/auth.service.spec.ts`

* 주의: 서비스 테스트는 process.env.JWT_SECRET, JWT_EXPIRES_IN, REFRESH_EXPIRES_DAYS를 스펙 내에서 설정합니다.

<img width="609" height="561" alt="스크린샷 2025-10-24 112709" src="https://github.com/user-attachments/assets/4e2168f5-982c-4a7c-8d4a-3fa716fbe4e0" />
