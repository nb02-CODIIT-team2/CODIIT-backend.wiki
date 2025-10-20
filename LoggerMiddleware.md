## 1. 개요
- 요청(Request)과 응답(Response) 정보를 콘솔에 출력하는 전역 로깅 미들웨어입니다.
- 각 요청의 HTTP 메서드, URL, 응답 상태코드, 처리 시간(ms) 을 기록합니다.
---

## 2. 파일 위치
- `src/common/middleware/logger.middleware.ts`
---

## 3. 구현 내용
```ts
import { Injectable, NestMiddleware } from '@nestjs/common';
import { Request, Response, NextFunction } from 'express';

@Injectable()
export class LoggerMiddleware implements NestMiddleware {
  use(req: Request, res: Response, next: NextFunction) {
    const start = Date.now();
    res.on('finish', () => {
      const duration = Date.now() - start;
      console.log(
        `[${req.method}] ${req.originalUrl} → ${res.statusCode} (${duration}ms)`
      );
    });
    next();
  }
}
```
---

## 4. AppModule 등록
```ts
import { Module, NestModule, MiddlewareConsumer } from '@nestjs/common';
import { LoggerMiddleware } from './common/middleware/logger.middleware';

@Module({ /* ... */ })
export class AppModule implements NestModule {
  configure(consumer: MiddlewareConsumer) {
    consumer.apply(LoggerMiddleware).forRoutes('*');
  }
}
```
---

## 5. 동작 예시
<img width="889" height="259" alt="스크린샷 2025-10-20 181907" src="https://github.com/user-attachments/assets/7a066c5a-566e-4d57-9796-50fbac5bd926" />


