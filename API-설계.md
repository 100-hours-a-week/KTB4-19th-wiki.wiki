# REST API 명세서

> Google Sheets [API설계서](https://docs.google.com/spreadsheets/d/1PI4U3lwL1AtHHlWitjjKRwOFnXqX84ydxuwT-B4AOaY/edit?usp=sharing) 탭을 기준으로 API를 도메인과 URI prefix별로 정리한다.

## 1. 기본 정보

- Base path: `/api/v1`
- JSON 필드명: `camelCase`
- 인증 방식: `Authorization: Bearer {accessToken}`
- Refresh Token: HttpOnly 쿠키
- 엔드포인트: 인증·계정, 파일, 알림, 관리자, 입주민

## 2. URI 구조

```text
/api/v1
├── auth/**                         인증·세션
├── users/**                        사용자·알림
├── terms/**                        약관
├── files/**                        첨부파일
├── managers/me/**                  관리자 기능
└── residents/me/**                입주민 기능
```

입주민 prefix는 현재 시트 기준 `/api/v1/residents/me`를 사용한다.

## 3. 공통 응답 계약

### 3.1 성공 응답

일반적인 2xx JSON 응답은 `data`를 반환한다.

```json
{
  "data": {}
}
```

`data`는 단일 객체, 배열, `null` 중 하나다.

| 상태 | 의미 |
|---|---|
| `200 OK` | 조회·수정·삭제 성공 |
| `201 Created` | 리소스 생성 성공 |
| `202 Accepted` | 비동기 처리를 접수했으며 결과는 이후 이벤트로 전달 |

### 3.2 실패 응답

모든 4xx·5xx 응답은 `message`, 단수 `error`, `data: null`을 가진다.

```json
{
  "message": "입력값이 유효하지 않습니다.",
  "error": {
    "code": "VALIDATION_FAILED",
    "details": {
      "violations": [
        {
          "field": "email",
          "reason": "이메일 형식이 올바르지 않습니다."
        }
      ]
    }
  },
  "data": null
}
```

`error.details`는 오류 종류에 따라 다음 형태를 사용할 수 있다.

- 검증 실패: `violations: [{ field, reason }]`
- 특정 리소스·필드 오류: `field`, `reason`
- 인증·인가 오류: `reason`
- 요청 제한: `retryAfterSeconds`
- 내부 오류: `details: {}`

### 3.3 상태 코드 기준

| 상태 | 사용 기준 |
|---|---|
| `400` | JSON 문법 오류, 필수 입력 누락, 요청 형식 오류 |
| `401` | 인증 정보 없음·만료·유효하지 않은 토큰 |
| `403` | 인증은 되었지만 역할·소유권·접근 권한 부족 |
| `404` | 요청한 리소스가 존재하지 않음 |
| `409` | 중복·상태 충돌·이미 처리된 요청 |
| `422` | 값의 형식·범위·허용 목록 검증 실패 |
| `429` | 요청 제한 초과 |
| `500` | 서버 내부 오류 |

### 3.4 SSE 응답

실시간 알림은 일반 JSON 응답이 아니라 `text/event-stream`으로 정의한다.

```text
id: 1025
event: notification
data: {"userNotiId":"1025"}
```

SSE 연결 자체의 인증·서버 오류는 공통 오류 구조를 사용하고, 연결 후 이벤트의 `data` payload는 별도 이벤트 계약으로 관리한다.

## 4. 도메인별 API

아래 표의 URI는 반복을 줄이기 위해 `/api/v1`을 생략했다. 예를 들어 `/auth/login`은 `/api/v1/auth/login`을 의미한다.

### 4.1 인증·계정·약관

URI prefix: `/api/v1/auth`, `/api/v1/users`, `/api/v1/terms`

| Method | URI | 성공 | 설명 |
|---|---|---:|---|
| `GET` | `/users/email-availability?email={email}` | 200 | 이메일 사용 가능 여부 확인 |
| `POST` | `/auth/signup` | 201 | 이메일·프로필·약관으로 회원가입 |
| `POST` | `/auth/login` | 200 | 이메일·비밀번호 인증 및 Access Token 발급 |
| `POST` | `/auth/reissue` | 200 | Refresh Token으로 Access Token 재발급 |
| `POST` | `/auth/logout` | 200 | 서버에 저장된 Refresh Token 무효화 |
| `GET` | `/users/me` | 200 | 현재 사용자 프로필·역할·약관 조회 |
| `PATCH` | `/users/me` | 200 | 현재 사용자 정보 부분 수정 |
| `GET` | `/terms` | 200 | 약관 목록 조회 |
| `GET` | `/terms/{termsType}` | 200 | 특정 약관 본문 조회 |

역할·프로필 수정은 PATCH 의미에 맞게 전달된 필드만 반영한다. 역할이 이미 확정된 계정의 다른 역할 변경은 `409`로 처리한다.

### 4.2 파일

URI prefix: `/api/v1/files`

| Method | URI | 성공 | 설명 |
|---|---|---:|---|
| `POST` | `/files` | 201 | S3 presigned PUT URL 발급 |
| `PATCH` | `/files/{attachmentId}` | 200 | S3 업로드 완료 처리 |

현재 API 계약은 업로드 시 `uploadUrl`, 조회·표시 시 `fileUrl`을 사용한다. 내부 S3 식별자 `fileKey`는 API 응답에 포함하지 않는다.

### 4.3 알림

URI prefix: `/api/v1/users/me/notifications`

| Method | URI | 성공 | 설명 |
|---|---|---:|---|
| `GET` | `/users/me/notifications/stream` | 200 SSE | 실시간 알림 이벤트 구독 |
| `GET` | `/users/me/notifications?page=0&size=20` | 200 | 알림 목록 조회 |
| `GET` | `/users/me/notifications/unread-count` | 200 | 미읽음 알림 수 조회 |
| `PATCH` | `/users/me/notifications/{userNotiId}` | 200 | 특정 알림 읽음 처리 |
| `PATCH` | `/users/me/notifications` | 200 | 전체 알림 읽음 처리 |

읽음 상태의 원천 값은 `readAt`이다. 프론트는 `isRead = (readAt !== null)`로 파생해 사용할 수 있으며, 응답에 두 필드를 함께 노출할 때도 둘의 값은 항상 일치해야 한다. 목록 조회만으로 읽음 처리하지 않는다.

### 4.4 관리자

URI prefix: `/api/v1/managers/me`

#### 관리자·건물·호실

| Method | URI | 성공 | 설명 |
|---|---|---:|---|
| `GET` | `/managers/me` | 200 | 관리자 마이페이지 조회 |
| `POST` | `/managers/me/buildings` | 201 | 관리 건물 등록 |
| `GET` | `/managers/me/buildings/{buildingId}` | 200 | 건물 정보 조회 |
| `POST` | `/managers/me/buildings/{buildingId}/rooms` | 201 | 호실 일괄 생성 |
| `GET` | `/managers/me/buildings/{buildingId}/rooms/summary` | 200 | 건물 입주 현황 요약 조회 |
| `GET` | `/managers/me/buildings/{buildingId}/rooms` | 200 | 호실 목록 조회 |
| `GET` | `/managers/me/rooms/{roomId}` | 200 | 호실 상세 조회 |
| `POST` | `/managers/me/rooms/{roomId}/invitation-codes` | 201 | 초대코드 발급·재발급 |
| `DELETE` | `/managers/me/rooms/{roomId}/invitation-codes/{codeId}` | 200 | 초대코드 취소 |
| `DELETE` | `/managers/me/rooms/{roomId}/resident` | 200 | 입주민 퇴실 처리 |

모든 관리자 조회는 인증 사용자와 관리 건물의 소유 경로를 서버에서 확인한다. 클라이언트가 전달한 `managerId`나 임의의 건물 ID만으로 권한을 판단하지 않는다.

#### 관리자 민원·대화

| Method | URI | 성공 | 설명 |
|---|---|---:|---|
| `GET` | `/managers/me/buildings/{buildingId}/complaints/summary` | 200 | 민원 처리 상태 요약 |
| `GET` | `/managers/me/complaints?keyword=...&status=...&page=0&size=20` | 200 | 민원 검색·필터·정렬 목록 |
| `GET` | `/managers/me/complaints/{complaintId}` | 200 | 민원 상세 조회 |
| `PATCH` | `/managers/me/complaints/{complaintId}` | 200 | 민원 처리 상태 변경 |
| `GET` | `/managers/me/conversations/{conversationId}/messages?cursor=...&size=20` | 200 | 민원 원본 대화 조회 |

민원 목록은 `keyword`, 반복 또는 다중 상태 필터, 긴급 여부, 건물·호실 범위를 조합할 수 있다.

#### 관리자 인사이트·문서

| Method | URI | 성공 | 설명 |
|---|---|---:|---|
| `GET` | `/managers/me/buildings/{buildingId}/insights/summary` | 200 | 홈 카드용 AI 인사이트 요약 |
| `GET` | `/managers/me/buildings/{buildingId}/insights?category=...&size=3` | 200 | 인사이트 목록 조회 |
| `GET` | `/managers/me/buildings/{buildingId}/documents/summary` | 200 | 운영규칙 문서 등록 현황 |
| `GET` | `/managers/me/documents?keyword=...&page=0&size=20` | 200 | 문서 검색 목록 |
| `GET` | `/managers/me/documents/{documentId}` | 200 | 문서 상세 조회 |
| `POST` | `/managers/me/documents` | 201 | 문서 등록 |
| `PUT` | `/managers/me/documents/{documentId}` | 200 | 문서 전체 교체 |
| `DELETE` | `/managers/me/documents/{documentId}` | 200 | 문서 삭제 |

문서 수정은 전체 리소스 교체 의미의 PUT으로 정의되어 있다.

### 4.5 입주민

URI prefix: `/api/v1/residents/me`

#### 입주·초대

| Method | URI | 성공 | 설명 |
|---|---|---:|---|
| `GET` | `/residents/me` | 200 | 입주민 마이페이지·소속 조회 |
| `GET` | `/residents/me/invitation-codes/{code}` | 200 | 초대코드 검증 |
| `PUT` | `/residents/me/room` | 200 | 초대코드로 세대 연결 확정 |

초대코드 검증과 세대 연결은 인증된 사용자와 대상 호실의 소유·상태를 서버에서 확인한다.

#### 입주민 대화·생활도우미

| Method | URI | 성공 | 설명 |
|---|---|---:|---|
| `GET` | `/residents/me/conversations?keyword=...&page=0&size=20` | 200 | 대화 목록·최근 대화 조회 |
| `POST` | `/residents/me/conversations` | 201 | 첫 메시지로 대화 시작 |
| `POST` | `/residents/me/conversations/{conversationId}/messages` | 202 | 대화 메시지 접수, AI 답변은 SSE/event로 전달 |
| `GET` | `/residents/me/conversations/{conversationId}/messages?cursor=...&size=20` | 200 | 대화 메시지 목록 조회 |
| `PATCH` | `/residents/me/conversations/{conversationId}` | 200 | 대화 종료 |

AI 답변은 `202 Accepted`로 메시지를 접수한 뒤 SSE/event로 전달한다. 같은 HTTP 응답에 assistant 메시지를 즉시 포함하지 않는다.

#### 입주민 민원

| Method | URI | 성공 | 설명 |
|---|---|---:|---|
| `POST` | `/residents/me/complaints` | 201 | 대화를 민원으로 전환 |
| `GET` | `/residents/me/complaints?keyword=...&status=...&page=0&size=20` | 200 | 본인 민원 목록 조회 |
| `GET` | `/residents/me/complaints/{complaintId}` | 200 | 본인 민원 상세 조회 |

민원 조회는 인증 사용자에서 `Complaints.user_id`로 이어지는 소유권 경로를 확인한다.

## 5. 페이지네이션·정렬 기준

`page`와 `pageSize`는 엔드포인트가 아니라 목록 응답 `data` 안의 페이지 메타데이터다. 외부 API는 0-based 페이지를 사용한다.

| API | 요청 query | 응답 필드 |
|---|---|---|
| 알림 목록 | `page=0&size=20` | `data.page=0`, `data.pageSize=20` |
| 관리자 민원 목록 | `page=0&size=20` | `data.page=0`, `data.pageSize=20` |
| 관리자 문서 목록 | `page=0&size=20` | `data.page=0`, `data.pageSize=20` |
| 입주민 대화 목록 | `page=0&size=20` | `data.page=0`, `data.pageSize=20` |
| 입주민 민원 목록 | `page=0&size=20` | `data.page=0`, `data.pageSize=20` |

`pageSize`는 `size` query 값을 camelCase로 표현한 응답 필드다. 첫 페이지는 `page=0`, 기본 크기는 `size=20`이다.

그 외 목록 API는 cursor 기반(`cursor`, `nextCursor`)이거나 `size`만 사용하며 `page/pageSize`를 반환하지 않는다.

페이지네이션 표준은 다음과 같다.

| 항목 | 적용 기준 | 설명 |
|---|---|---|
| 페이지 query | `page` | 0부터 시작 |
| 페이지 크기 query | `size` | 기본 20 |
| 시작 페이지 | `0` | 첫 페이지 |
| 응답 필드 | `page`, `pageSize` | camelCase로 유지 |
| 목록 필드 | `items`, `complaints`, `documents`, `messages` | 리소스별 명칭을 명시적으로 유지 |

민원 최근 정렬은 `createdAt DESC`, 같은 시각이면 `complaintId DESC`를 사용한다. 긴급 민원은 미해결 상태만 최대 3건으로 제한한다.



이 기준으로 Google Sheets와 구현 계약을 동일하게 유지한다.
