## Users 모듈 유닛 테스트 문서
- 본 문서는 users.controller.spec.ts와 users.service.spec.ts의 테스트 목적, 시나리오, 목(mock) 구성, 검증 포인트를 정리합니다. (NestJS + Jest)
---

## 1. 테스트 대상
- ### 컨트롤러: UsersController
   - 엔드포인트:
     POST /api/users (회원가입),
     GET /api/users/me,
     PATCH /api/users/me,
     GET /api/users/me/likes,
     DELETE /api/users/delete

- ### 서비스: UsersService
   - 공개 메서드: create(dto), getMe(userId), updateMe(userId, dto), getMyLikes(userId), deleteMe(userId)

---
## 2. 공통 환경 & 목(Mock)
- ### 공통
   - 테스트 프레임워크: Jest
   - Nest 테스트 헬퍼: @nestjs/testing (Test.createTestingModule)
   - 각 케이스 전후 jest.clearAllMocks()로 격리

- ### 컨트롤러 테스트에서의 목
   - UsersService를 **부분 목(Pick)**으로 구성:
      - create, getMe, updateMe, getMyLikes, deleteMe, findById
   - 요청자 정보 목 헬퍼:
      - makeAuthUser(userId) → AuthUser 타입 객체 생성
   - 도메인 페이로드:
      - aUserPayload(over?) → 컨트롤러 반환 검증 시 사용

- ### 서비스 테스트에서의 목
   - UsersRepository 전체를 수동 목으로 구성:
      - existsByEmail, create, findById, updateById, findLikesByUserId, deleteById

   - bcrypt 목:
      - compare(plain, hash) → 해시가 hashed:${plain}이면 true
      - hash(plain, saltOrRounds) → hashed:${plain} 반환
- ### 도메인 더미:
   - aDbUser(over?) → Prisma User 스키마에 대응
   - toUserPayload로 UserPayload 변환 검증

---
## 3. UsersController 테스트 시나리오

케이스 | 요청 | 서비스 목 동작 | 기대 응답/행동 | 검증 포인트
-- | -- | -- | -- | --
POST /api/users (회원가입 위임) | CreateUserDto | create(dto) → { user: payload(id:'u100') } | 반환 객체의 user.id === 'u100' | 서비스 호출 1회, 인자 동일성(toEqual(dto))
GET /api/users/me (내 정보) | AuthUser{ userId:'u1' } | getMe('u1') → payload('u1') | 반환 객체의 id === 'u1' | 서비스 호출 1회, 인자 'u1'
PATCH /api/users/me (내 정보 수정) | AuthUser('u1'), UpdateUserDto | updateMe('u1', dto) → 이름 변경 payload | name === '바뀐이름' | 서비스 호출 1회, 인자 매칭
GET /api/users/me/likes (관심 스토어) | AuthUser('u1') | getMyLikes('u1') → [] | [] 반환 | 서비스 호출 1회, 인자 'u1'
DELETE /api/users/delete (회원 탈퇴) | AuthUser('u1') | deleteMe('u1') → void | { message: '회원 탈퇴가 완료되었습니다.' } | 서비스 호출 1회, 인자 'u1'

---

## 4. UsersService 테스트 시나리오
- ### create (회원가입)

케이스 | 사전 조건 | 기대 결과 | 핵심 검증
-- | -- | -- | --
이메일 중복 → ConflictException | existsByEmail(email) → true | ConflictException throw | existsByEmail 인자 이메일
성공 → UserPayload + 비번 해시 저장 | existsByEmail → false, create → aDbUser('u100', 'new@example.com', 'hashed:pw') | { user: payload(created) } | create 인자의 email/name/type/image(null)/passwordHash('hashed:pw') 정확성, 반환 payload 동일성

- ### getMe

케이스 | 사전 조건 | 기대 결과 | 핵심 검증
-- | -- | -- | --
유저 없음 → NotFoundException | findById → null | 예외 | 예외 타입
성공 | findById → aDbUser('u1') | payload('u1') | findById 인자 'u1', 반환 변환값 일치

- ### updateMe

케이스 | 사전 조건 | 기대 결과 | 핵심 검증
-- | -- | -- | --
유저 없음 → NotFoundException | findById → null | 예외 | 예외 타입
현재 비밀번호 불일치 → UnauthorizedException | findById → aDbUser(passwordHash:'hashed:DIFF') | 예외 | findById 호출 확인
이름/이미지 변경 (비번 미변경) | findById → aDbUser() , updateById → updated(name:'바뀜', image:'img.png') | payload(updated) | updateById('u1', data)에서 name/image만 포함, passwordHash 없음
비밀번호 변경 포함 | findById → aDbUser(), updateById → updated(passwordHash:'hashed:newPW') | payload(updated) | updateById의 data.passwordHash === 'hashed:newPW'

- ### getMyLikes

케이스 | 사전 조건 | 기대 결과 | 핵심 검증
-- | -- | -- | --
빈 배열 반환 | findLikesByUserId → [] | [] | findLikesByUserId('u1') 호출, 결과 동일성

- ### deleteMe

<!--StartFragment--><html><head></head><body>
케이스 | 사전 조건 | 기대 결과 | 핵심 검증
-- | -- | -- | --
유저 없음 → NotFoundException | findById → null | 예외 | 예외 타입
성공 → 삭제 호출 | findById → aDbUser('u1'), deleteById → void | (반환 없음) | deleteById('u1') 호출 1회

---

## 5. 주요 검증 포인트 요약
- **입력 위임 정확성**: 컨트롤러는 서비스에 정확한 인자로 단일 호출을 위임한다.
- **비밀번호 처리**:
   - create와 updateMe(비번 변경)에서 bcrypt.hash 결과(hashed:${plain})가 저장되는지 확인.
   - updateMe 시 현재 비밀번호는 bcrypt.compare로 검증하며 불일치 시 UnauthorizedException.

- **DTO 반영 규칙**:
프로필 수정에서 비번 변경이 없는 경우 passwordHash가 업데이트 페이로드에 포함되지 않도록 보장.

- **예외 흐름**:
   - ConflictException(이메일 중복), NotFoundException(존재하지 않는 유저), UnauthorizedException(비번 불일치) 케이스를 모두 커버.

- **반환 모델**:
   - 서비스는 항상 toUserPayload로 매핑된 도메인 독립의 UserPayload를 반환함을 확인.

---
## 6. 실행 방법
- 의존성 설치
`npm ci`

- 테스트 실행
`npx jest src/users/users.controller.spec.ts`, `npx jest src/users/users.service.spec.ts`

<img width="615" height="237" alt="스크린샷 2025-10-24 134520" src="https://github.com/user-attachments/assets/d4836710-d1be-45ec-9b0e-d72181143ee6" />
<img width="594" height="425" alt="스크린샷 2025-10-24 134457" src="https://github.com/user-attachments/assets/d5dca80b-b8dc-4c3c-8f02-7ab1d7874a1b" />

