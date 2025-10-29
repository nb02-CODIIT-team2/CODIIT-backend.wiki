## 1. 개요
- 컨트롤러(Controller)는 클라이언트의 요청을 받아
  **서비스(Service)**로 전달하고, 처리된 결과를 응답으로 반환합니다.
- 컨트롤러 내부의 각 메서드는 **요청 핸들러(Request Handler)** 역할을 합니다.
---

## 2. 예시
### 2-1. UsersController 예시
```ts
import { Controller, Get, Post, Patch, Body, Param } from '@nestjs/common';
import { UsersService } from './users.service';
import { UpdateUserDto } from './dto/update-user.dto';
import { CreateUserDto } from './dto/create-user.dto';

@Controller('users')
export class UsersController {
  constructor(private readonly usersService: UsersService) {}

  // 전체 유저 조회
  @Get()
  getAllUsers() {
    return this.usersService.findAll();
  }

  // 특정 유저 조회
  @Get(':id')
  getUserById(@Param('id') id: string) {
    return this.usersService.findOne(id);
  }

  // 회원가입 (유저 생성)
  @Post()
  createUser(@Body() dto: CreateUserDto) {
    return this.usersService.create(dto);
  }

  // 회원 정보 수정
  @Patch(':id')
  updateUser(@Param('id') id: string, @Body() dto: UpdateUserDto) {
    return this.usersService.update(id, dto);
  }
}
```

### 2-2. 동작 흐름
```bash
[GET] /users → getAllUsers() → UsersService.findAll()
[GET] /users/:id → getUserById() → UsersService.findOne(id)
[POST] /users → createUser() → UsersService.create(dto)
[PATCH] /users/:id → updateUser() → UsersService.update(id, dto)
```

### 2-3. 특징
- 각 메서드는 RESTful API 구조를 따름
- URL + HTTP 메서드 조합으로 요청이 매핑됨
- 데이터 검증은 DTO(CreateUserDto, UpdateUserDto)를 통해 수행

### 2-4. AuthController 예시
```ts
import { Controller, Post, Body, Res, Req } from '@nestjs/common';
import { AuthService } from './auth.service';
import { LoginDto } from './dto/login.dto';
import { Response, Request } from 'express';

@Controller('auth')
export class AuthController {
  constructor(private readonly authService: AuthService) {}

  // 로그인
  @Post('login')
  async login(@Body() dto: LoginDto, @Res({ passthrough: true }) res: Response) {
    const { accessToken, refreshToken, user } = await this.authService.login(dto, res);
    return { user, accessToken, refreshToken };
  }

  // 로그아웃
  @Post('logout')
  async logout(@Req() req: Request, @Res({ passthrough: true }) res: Response) {
    await this.authService.logout(req, res);
    return { message: '로그아웃 되었습니다.' };
  }
}
```

### 2-5. 동작 흐름
```bash
[POST] /auth/login → login() → AuthService.login()
[POST] /auth/logout → logout() → AuthService.logout()
```

### 2-6. 특징
- 로그인 성공 시 AccessToken / RefreshToken 발급 및 쿠키 설정
- 로그아웃 시 토큰 및 세션 삭제 처리
- `@Res({ passthrough: true })` 로 Express Response 객체 사용 가능
---

## 3. 컨트롤러 메서드 작성 시 주의사항

구분 | 설명
-- | --
비즈니스 로직 분리 | 컨트롤러에서는 로직 처리 대신 서비스 호출만 담당
DTO 사용 | 요청 데이터 유효성 검사 필수
명확한 라우팅 | URL과 HTTP 메서드로 역할이 드러나게 설계
에러 처리 | 예외 발생 시 HttpException 사용 (ex: 404, 401 등)
