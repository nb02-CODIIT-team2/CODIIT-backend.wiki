수정!
## 1) Auth / Sessions
### POST /auth/login

요약: 로그인 → 액세스/리프레시 발급 + 세션 생성

인증: 공개

Req: { email, password }

Res(200): { accessToken, expiresIn, refreshToken, session:{ id, userId, expiresAt, createdAt } }

POST /auth/refresh

요약: 리프레시로 액세스 재발급(회전)

인증: refreshToken(쿠키/Body)

Req: { refreshToken? }

Res(200): { accessToken, refreshToken, session }

오류: 401(무효), 409(재사용 감지)

POST /auth/logout

요약: 현재 세션 로그아웃

인증: JWT or refresh

Res: 204

POST /auth/logout-all

요약: 모든 기기 로그아웃(유저의 모든 세션 폐기)

인증: JWT

Res: 204

GET /sessions/me

요약: 내 세션 목록

인증: JWT

Query: page, limit, activeOnly

Res(200): { data:[{ id,userId,expiresAt,createdAt,agent,ip }], page,limit,total }

2) Users
GET /users/me

요약: 내 프로필 조회

인증: JWT

Res(200): { id,name,email,type,image,points,gradeLevel,createdAt,updatedAt }

PATCH /users/me

요약: 내 프로필 수정(이름/이미지 등)

인증: JWT

Req: { name?, image? }

Res(200): User

DELETE /users/me

요약: 계정 소프트 삭제(deletedAt)

인증: JWT

Res: 204

POST /users/me/upgrade-to-seller

요약: 판매자 전환(스토어 개설 플로우 연계)

인증: JWT

Res(200): { type:'SELLER' }

3) Stores
POST /stores

요약: 스토어 개설(판매자 1:1)

인증/권한: JWT + SELLER

Req: { name,address,detailAddress,phoneNumber,content,image? }

Res(201): Store

GET /stores/:storeId

요약: 스토어 상세

인증: 공개

Res(200): Store

POST /stores/:storeId/favorites

요약: 스토어 찜

인증: JWT

Res(201): { id, storeId, userId, createdAt }

DELETE /stores/:storeId/favorites

요약: 스토어 찜 해제

인증: JWT

Res: 204

4) Products
POST /products

요약: 상품 등록(+ 카테고리/재고 연결)

인증/권한: JWT + SELLER

Req: { name,content?,image?,price,discountRate?,discountStartTime?,discountEndTime?, categoryName, stocks:[{ sizeName, quantity }] }

Res(201): Product

GET /products

요약: 상품 목록(카테고리/검색/정렬/페이징)

인증: 공개

Query: q, category, storeId, page, limit, sort

Res(200): Product[]

GET /products/:productId

요약: 상품 상세(스토어 포함)

인증: 공개

Res(200): Product + { store }

PATCH /products/:productId

요약: 상품 수정(본인 스토어 소유만)

인증/권한: JWT + SELLER(소유 확인)

Req: 부분 업데이트

Res(200): Product

DELETE /products/:productId

요약: 상품 삭제(본인 스토어 소유만)

인증/권한: JWT + SELLER(소유 확인)

Res: 204

5) Cart
GET /carts/me

요약: 내 장바구니 조회

인증: JWT

Res(200): { id,buyerId,quantity,items:[{ productId,sizeId,quantity }] }

POST /carts/me/items

요약: 아이템 추가/증가

인증: JWT

Req: { productId, sizeId, quantity }

Res(200/201): Cart

PATCH /carts/me/items/:itemId

요약: 수량 변경

인증: JWT

Req: { quantity }

Res(200): Cart

DELETE /carts/me/items/:itemId

요약: 아이템 제거

인증: JWT

Res: 204

6) Orders & Payments
POST /orders

요약: 주문 생성(장바구니/바로구매)

인증: JWT

Req: { items:[{ productId, sizeId, quantity }], recipientName,recipientPhone,address, usePoint? }

Res(201): Order (items 포함)

GET /orders/me

요약: 내 주문 목록

인증: JWT

Query: status?, page, limit, sort

Res(200): Order[]

GET /orders/:orderId

요약: 주문 상세(아이템/결제/포인트 로그)

인증: JWT(소유자)

Res(200): Order + items + payments + pointLogs

PATCH /orders/:orderId/cancel

요약: 주문 취소(상태 전환, 포인트 환원)

인증: JWT(소유자)

Res(200): Order

POST /payments/:orderId/confirm

요약: 결제 확정 → 포인트 적립

인증: JWT(소유자) 또는 내부 훅

Res(200): { payment, order, pointLogs[] }

7) Points (PointTransaction)
GET /users/me/points

요약: 내 포인트 요약(총액/적립/차감)

인증: JWT

Res(200): { points, earnTotal, spendTotal, lastUpdatedAt }

GET /users/me/point-ledger

요약: 내 포인트 원장(페이징)

인증: JWT

Query: from?, to?, page, limit, sort

Res(200): { data: PointTransaction[], page, limit, total }

POST /admin/points/adjust

요약: 관리자 조정(적립/차감)

인증/권한: JWT + ADMIN

Req: { userId, delta(≠0), reason, orderId?, idempotencyKey? }

Res(201): PointTransaction + balanceAfter

8) Inquiries & Answers
POST /products/:productId/inquiries

요약: 상품 문의 등록(비밀글 지원)

인증: JWT

Req: { title, content, isSecret? }

Res(201): Inquiry

GET /products/:productId/inquiries

요약: 상품 문의 목록(비밀글 권한 체크)

인증: 공개(단, 비밀글은 작성자/판매자만)

Res(200): Inquiry[](+ reply 포함)

POST /inquiries/:inquiryId/answers

요약: 문의 답변 등록(판매자)

인증/권한: JWT + SELLER(해당 상품 스토어 소유)

Req: { content }

Res(201): Answer (Inquiry.status=CompletedAnswer)

9) Reviews
POST /products/:productId/reviews

요약: 리뷰 작성(별점/내용)

인증: JWT

Req: { rating(1~5), content }

Res(201): Review

GET /products/:productId/reviews

요약: 리뷰 목록

인증: 공개

Query: page, limit, sort

Res(200): Review[]

PATCH /reviews/:reviewId

요약: 리뷰 수정(작성자)

인증: JWT

Req: { rating?, content? }

Res(200): Review

DELETE /reviews/:reviewId

요약: 리뷰 삭제(작성자)

인증: JWT

Res: 204

10) Notifications
GET /notifications/me

요약: 내 알림 목록(읽음/안읽음 필터)

인증: JWT

Query: isRead?, page, limit, sort

Res(200): Notification[]

PATCH /notifications/:id/read

요약: 단건 읽음 처리

인증: JWT

Res(200): { id, isRead:true, readAt }

공통 규칙 (요약)

인증: Bearer JWT, ADMIN/SELLER는 RolesGuard로 제어.

페이징: page(1), limit(20, ≤100), 정렬 sort=createdAt:desc.

시간: ISO 8601(UTC).

권한: 리소스 소유권(주문·리뷰·문의) 및 스토어 소유 검증 필수.

포인트: 원장 불변, 멱등 처리(Idempotency-Key) 권장.