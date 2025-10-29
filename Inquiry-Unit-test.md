# Review 모듈 유닛 테스트 문서

## 개요

Inquiry(문의) 모듈의 유닛 테스트는 
- **문의 작성자만 문의를 수정/삭제**할 수 있고, 
- **상품의 판매자만 답변을 등록/수정/삭제할 수 있도록 권한을 검증**
합니다.

테스트를 통해 **컨트롤러와 서비스 계층의 입력·출력, 예외 처리, 비즈니스 로직이 정상적으로 동작하는지** 확인합니다.

---

## 테스트 대상

### InquiryController
- 문의 및 답변 **생성, 조회, 수정, 삭제 API**의 요청/응답 및 예외 처리 검증

### InquiryService
- **문의/답변의 권한 체크**, **상태별 처리**, **예외 상황** 등 핵심 비즈니스 로직 검증

---

## 테스트 환경
- **테스트 프레임워크:** Jest  
- **Nest TestingModule** 사용  
- 각 테스트마다 `jest.clearAllMocks()`로 독립성 유지  
  - (*테스트 코드에 명시적으로 `clearAllMocks`는 없으나, `beforeEach`에서 Mock 객체가 재생성되므로 독립성 보장됨*)  
- 외부 의존성(`Repository`, `Guard`, `Service`)은 모두 **Mock 객체**로 대체  

---

## 주요 테스트 시나리오

### 1. 문의 목록 조회
**성공**
- 내가 작성한 문의 목록을 정상적으로 반환
- 페이지네이션 및 상태 필터 적용 검증

```

it('페이지네이션과 상태 필터로 문의 목록 조회', async () => {
  const query: GetInquiriesDto = {
    page: 2,
    pageSize: 10,
    status: AnswerStatus.CompletedAnswer,
  };
  const req = { user: mockUser };
  mockInquiryService.getMyInquiries.mockResolvedValue(mockResult);

  const result = await controller.getMyInquiries(req, query);

  expect(service.getMyInquiries).toHaveBeenCalledWith(
    mockUser.userId,
    query,
  );
  expect(result).toEqual(mockResult);
});

```
---

### 2. 문의 상세 조회
**성공**
- 문의 상세 정보 및 답변(존재 시) 반환

```
it('문의 상세 정보 조회', async () => {
  mockInquiryService.getInquiryDetail.mockResolvedValue(mockInquiry);

  const result = await controller.getInquiryDetail(inquiryId);

  expect(service.getInquiryDetail).toHaveBeenCalledWith(inquiryId);
  expect(result).toEqual(mockInquiry);
});
```
---

### 3. 문의 수정
**성공**
- 본인 문의를 정상적으로 수정(제목/내용/비밀글 여부 등 부분 수정 가능)

**실패**
- 존재하지 않는 문의 → NotFoundException
- 타인 문의 수정 → UnauthorizedException
- 답변이 이미 달린 문의 수정 → ConflictException
```
it('문의 제목만 수정', async () => {
  const body: UpdateInquiryDto = { title: '수정된 제목' };
  mockInquiryService.updateInquiry.mockResolvedValue(mockUpdatedInquiry);

  const result = await controller.updateInquiry(req, inquiryId, body);

  expect(service.updateInquiry).toHaveBeenCalledWith(
    mockUser.userId,
    inquiryId,
    { title: body.title },
  );
  expect(result).toEqual(mockUpdatedInquiry);
});

```

---

### 4. 문의 삭제
**성공**
- 본인 문의 정상 삭제

**실패**
- 타인 문의 삭제 → UnauthorizedException
```
it('문의 삭제', async () => {
  mockInquiryService.deleteInquiry.mockResolvedValue(mockDeleteResult);

  const result = await controller.deleteInquiry(req, inquiryId);

  expect(service.deleteInquiry).toHaveBeenCalledWith(
    mockUser.userId,
    inquiryId,
  );
  expect(result).toEqual(mockDeleteResult);
});
```
---

### 4. 문의 삭제
**성공**
- 본인 문의 정상 삭제

**실패**
- 타인 문의 삭제 → UnauthorizedException
```
it('문의 삭제', async () => {
  mockInquiryService.deleteInquiry.mockResolvedValue(mockDeleteResult);

  const result = await controller.deleteInquiry(req, inquiryId);

  expect(service.deleteInquiry).toHaveBeenCalledWith(
    mockUser.userId,
    inquiryId,
  );
  expect(result).toEqual(mockDeleteResult);
});
```

---

### 5. 답변 등록
**성공**
- 상품의 판매자가 문의에 답변 등록

**실패**
- 존재하지 않는 문의 → NotFoundException
- 문의 상품의 판매자가 없는 경우 → NotFoundException
- 상품의 판매자가 아닌 경우 → UnauthorizedException
- 이미 답변이 달린 문의 → ConflictException

```
it('답변 등록', async () => {
  const body: ReplyContentDto = { content: '답변 내용' };
  mockInquiryService.createReply.mockResolvedValue(mockReply);

  const result = await controller.createReply(req, inquiryId, body);

  expect(service.createReply).toHaveBeenCalledWith(
    mockUser.userId,
    inquiryId,
    body,
  );
  expect(result).toEqual(mockReply);
});
```

---

### 6. 답변 상세 조회
**성공**
- 답변 상세 정보 반환

**실패**
- 존재하지 않는 답변 → NotFoundException

```
it('답변 상세 정보 조회', async () => {
  mockInquiryService.getReplyDetail.mockResolvedValue(mockReply);

  const result = await controller.getReplyDetail(replyId);

  expect(service.getReplyDetail).toHaveBeenCalledWith(replyId);
  expect(result).toEqual(mockReply);
});
```

---

### 7. 답변 수정
**성공**
- 본인(판매자)이 작성한 답변 정상 수정

**실패**
- 존재하지 않는 답변 → NotFoundException
- 타인 답변 수정 → UnauthorizedException

```
it('답변 수정', async () => {
  const body: ReplyContentDto = { content: '수정된 답변 내용' };
  mockInquiryService.updateReply.mockResolvedValue(mockUpdatedReply);

  const result = await controller.updateReply(req, replyId, body);

  expect(service.updateReply).toHaveBeenCalledWith(
    mockUser.userId,
    replyId,
    body,
  );
  expect(result).toEqual(mockUpdatedReply);
});
```

---

### 8. 답변 삭제
**성공**
- 본인(판매자)이 작성한 답변 정상 삭제

**실패**
- 존재하지 않는 답변 삭제 → NotFoundException
- 타인 답변 삭제 → UnauthorizedException
```
it('답변 삭제', async () => {
  mockInquiryService.deleteReply.mockResolvedValue(mockDeleteResult);

  const result = await controller.deleteReply(req, replyId);

  expect(service.deleteReply).toHaveBeenCalledWith(
    mockUser.userId,
    replyId,
  );
  expect(result).toEqual(mockDeleteResult);
});
```
---

## 테스트 코드 구조
- Jest 기반으로 **컨트롤러/서비스 각각 독립 테스트**  
- **Mock Repository, Mock Service**를 통해 외부 의존성 제거  
- 각 메서드별로 **성공/실패 케이스를 분리하여 검증**  
- 예외 발생 시 **정확한 Exception 타입 및 메시지** 확인  

---

## 검증 포인트 요약
| 구분 | 검증 항목 |
|------|------------|
| **권한 검증** | 문의 작성자만 수정/삭제 가능 |
| **예외 처리** | `Unauthorized / NotFound / Conflict` 케이스 완전 커버 |
| **입력 위임 정확성** | 컨트롤러 → 서비스 호출 시 인자 검증 |
| **반환 모델 일관성** | 서비스 결과를 API 응답 포맷으로 변환(컨트롤러에서 반환값 그대로 전달) |
| **테스트 독립성** | 각 테스트 간 상태 공유 없음 (Mock 객체 재생성) |

---

## 결론

Inquiry(문의) 모듈의 유닛 테스트는
- **권한 처리**, **상태별 예외** 등 핵심 로직을 사전에 검증하고,
- **예외 케이스를 명확히 테스트** 하여 
실제 서비스 운영 중 발생할 수 있는 오류를 방지하는 역할을 합니다.

테스트는 **신규 기능 추가 및 리팩토링 시 안정성을 보장**하며,
**핵심 도메인 로직에 대한 회귀 테스트(Regression Test)** 기반을 제공합니다.