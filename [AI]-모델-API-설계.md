# 모델 API 설계

## 배경과 설계 목표

집사이(zipsAI)는 관리 시스템에 익숙하지 않은 입주민과, 불완전한 민원을 반복 확인해야 하는 관리자를 위한 생활 관리 서비스다.

입주민은 “물이 안 나와요”라고 짧게 말하거나 사진만 올릴 수 있다. 이때 발생 위치·증상 등 처리에 필요한 정보가 충분하지 않으면 관리자가 다시 질문해야 하고, 민원 접수는 늦어진다. 건물 공지, 분리수거 규칙, 주차·관리 규정도 여러 문서에 흩어져 있어 입주민이 직접 필요한 정보를 찾기 어렵다.

집사이의 AI API는 입주민에게 정해진 민원 양식을 요구하는 대신, 자연어와 사진에서 필요한 정보를 단계적으로 수집해 확인 가능한 민원 초안으로 정리한다. 또한 건물 정보 질의에는 문서 근거를 함께 제공하고, 근거가 없을 때는 답변을 추정하지 않는다.

---

## 1. 설계한 API의 엔드포인트 목록과 기능 설명

### API 목록

| 구분 | Method | Endpoint | 호출 주체 | 기능 | 정상 결과 |
| --- | --- | --- | --- | --- | --- |
| **AI 대화** | `POST` | `/api/ai/converse` | Service Backend | 메시지 의도를 분류하고 민원 분석 또는 RAG를 수행 | 공통 `ConverseResponse` |
| **상태 확인** | `GET` | `/health` | 내부 운영 환경 | AI API와 필수 의존성의 준비 상태 확인 | `200` 또는 `503` |

### intent

| intent | AI 기능 | 예시 |
| --- | --- | --- |
| `complaint` | 민원 유형·위치·설명 추출, 누락 정보 질문 | “물이 안 들어와요.” |
| `knowledge_query` | 건물 문서 검색(RAG), 답변과 근거 반환 | “분리수거는 몇 시까지 할 수 있나요?” |
| `fallback` | 의도가 모호할 때 사용 목적 확인 | “이거 어떻게 해?” |

---

## 2. API의 입/출력 형식

### (1) AI 대화 — `POST /api/ai/converse`

#### 입력

```json
{
  "trace_id": "01JQ7X8K2M-001",
  "conversation_id": "conv-001",
  "building_id": 1,
  "current_intent": null,
  "resident_context": { "resident_id": 42, "unit_id": 302 },
  "message": {
    "text": "물이 안 들어와요",
    "image_urls": []
  },
  "conversation_history": [],
  "complaint_draft": null
}
```

| 필드 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| `trace_id` | string | O | Backend가 생성하는 요청 추적 ID |
| `conversation_id` | string | O | Backend가 관리하는 대화 식별자 |
| `building_id` | integer | O | RAG 검색 범위를 제한하는 건물 ID |
| `current_intent` | enum / null | X | 직전 응답의 의도. 첫 턴은 `null` |
| `resident_context` | object / null | X | 필요한 최소 사용자·세대 컨텍스트 |
| `message.text` | string / null | 조건부 | 현재 사용자 텍스트 |
| `message.image_urls` | string[] | 조건부 | Backend가 검증·업로드한 단기 접근 URL |
| `conversation_history` | object[] | X | 최근 대화 또는 요약된 대화 맥락 |
| `complaint_draft` | object / null | X | Backend가 저장한 이전 민원 초안 |

**입력 규칙**

- `message.text`, `message.image_urls` 중 하나 이상은 반드시 필요하다.
- `conversation_history`의 항목은 `{ "role": "user" | "assistant", "text": string }` 형식이다.
- 민원 수집 중에는 Backend가 이전 `intent`와 `complaint_draft`를 다시 전달한다.
- AI가 다른 의도로 전환해도 Backend는 기존 초안을 지우지 않으며, `intent = complaint` 응답만 현재 초안을 갱신한다.

#### 출력 — 민원 정보 수집 예시 (`200`)

```json
{
  "message": "AI_RESPONSE_SUCCESS",
  "data": {
    "trace_id": "01JQ7X8K2M-001",
    "intent": "complaint",
    "state": "collecting",
    "reply": "불편을 드려 죄송합니다. 물이 나오지 않는 위치를 알려주세요.",
    "next_action": "ASK_USER",
    "result": {
      "complaint_draft": {
        "issue_type": "FACILITY",
        "location": null,
        "description": "세대 내 물이 나오지 않음"
      },
      "missing_fields": ["location"]
    },
    "meta": {
      "model_id": "gemini-2.5-flash-lite",
      "timing_ms": { "total": 1490 }
    }
  }
}
```

| 공통 필드 | 타입 | 설명 |
| --- | --- | --- |
| `data.intent` | enum | `complaint`, `knowledge_query`, `fallback` |
| `data.state` | enum | 현재 대화 처리 상태 |
| `data.reply` | string | FE 채팅창에 표시할 문구 |
| `data.next_action` | enum | `ASK_USER`, `CONFIRM_WITH_USER`, `ANSWER_QUESTION` |
| `data.result` | object | 의도별 구조화 결과 |
| `data.meta` | object | 모델·처리 시간 등 운영용 정보. 기본적으로 FE에 전달하지 않음 |

#### 응답 상태와 화면 동작

| intent | state | `result` 형식 | FE 동작 |
| --- | --- | --- | --- |
| `complaint` | `collecting` | `complaint_draft`, `missing_fields` | 추가 질문 표시 |
| `complaint` | `ready_to_create` | 완성된 `complaint_draft` | 민원 확인 카드 표시 |
| `knowledge_query` | `answered` | `citations[]` | 답변과 근거 문서 표시 |
| `knowledge_query` | `no_evidence` | 빈 `citations[]` | 근거 부족 안내 표시 |
| `fallback` | `clarifying` | `{}` | 사용 목적 확인 질문 표시 |

`complaint_draft`는 아래 세 필드로 구성한다. V1에서는 세 필드가 모두 채워져야 `ready_to_create`가 된다.

| 필드 | 타입 | 규칙 |
| --- | --- | --- |
| `issue_type` | enum | `FACILITY`, `CLEANLINESS`, `NOISE`, `SECURITY`, `OTHER` |
| `location` | string | 민원 발생 장소. 예: `302호 욕실`, `지하 1층 주차장` |
| `description` | string | 사용자가 말하거나 사진에서 확인한 문제 설명 |

#### 오류 응답

```json
{
  "error": {
    "code": "INVALID_MESSAGE",
    "message": "text 또는 image_urls 중 하나 이상이 필요합니다.",
    "trace_id": "01JQ7X8K2M-001"
  }
}
```

| HTTP | 오류 코드 | 발생 조건 | Backend 대응 |
| --- | --- | --- | --- |
| `400` | `INVALID_MESSAGE` | 텍스트와 이미지가 모두 비어 있음 | 입력 요청 |
| `401` | `UNAUTHORIZED_CALLER` | 내부 서비스 토큰 없음·만료 | 호출 차단·보안 로그 |
| `422` | `INVALID_SCHEMA` | 필드 타입·필수값이 스키마와 불일치 | 요청 데이터 수정 |
| `502` | `DEPENDENCY_FAILURE` | LLM 또는 Vector DB 호출 실패 | 재시도 또는 장애 안내 |
| `504` | `AI_TIMEOUT` | AI 처리 시간 초과 | 재시도 안내 |

`no_evidence`는 오류가 아닌 정상 `200` 응답이다. 건물 문서에 근거가 없으면 답변을 추정해 만들지 않는다.

### (2) 상태 확인 — `GET /health`

```json
{
  "status": "ok",
  "service": "ai-api",
  "dependencies": {
    "model": "ready",
    "vector_db": "ready"
  }
}
```

외부 사용자에게 공개하지 않으며, 운영 환경에서만 호출한다. 필수 의존성을 사용할 수 없으면 `503`을 반환한다.

---

## 3. 해당 API가 서비스 전체 구조에서 차지하는 역할과 연동 관계

### 서비스 구조

```mermaid
flowchart LR
    U[입주민] --> FE[Frontend\n채팅 · 사진 · 확인 카드]

    subgraph SERVICE[서비스 영역]
      BE[Service Backend\n인증 · 대화 상태 · 민원 CRUD]
      DB[(Service DB\n대화 · 민원)]
      OS[(Image Storage\n검증된 이미지)]
    end

    subgraph AI[AI 내부망]
      API[AI FastAPI\nPOST /converse]
      IR[Intent Router]
      CS[Complaint Service\n민원 초안 추출]
      KS[Knowledge Service\nRAG · citations]
      VDB[(Vector DB\n건물 문서)]
    end

    FE --> BE
    BE <--> DB
    BE --> OS
    BE -- 서비스 토큰 + 최소 컨텍스트 --> API
    API --> IR
    IR -->|complaint| CS
    IR -->|knowledge_query| KS
    KS -->|building_id 필터| VDB
    API -- ConverseResponse --> BE
    BE --> FE
```

### 책임 경계

| 영역 | 담당 기능 | 담당하지 않는 기능 |
| --- | --- | --- |
| Frontend | 메시지 입력, 답변·근거 표시, 민원 확인 카드 표시 | 인증 판정, 민원 저장, 모델 추론 |
| Service Backend | 사용자 인증·건물 권한, 대화/초안 저장, 이미지 검증·업로드, 실제 민원 생성 | 의도 분류, RAG 답변 생성 |
| AI FastAPI | 의도 분류, 민원 정보 추출, RAG 검색·답변, 근거 반환 | 사용자 권한 부여, 민원 DB 직접 쓰기 |

### 민원 확정 흐름

```mermaid
flowchart TD
    A[사용자 텍스트·사진] --> B[Backend: 인증·건물 권한 확인\n메시지·이미지 저장]
    B --> C[AI: POST /converse]
    C --> D{intent}
    D -->|complaint| E[초안 생성 또는 보완]
    E --> F{필수 3개 필드 완료?}
    F -->|아니오| G[collecting\n추가 질문]
    F -->|예| H[ready_to_create\nFE 확인 카드]
    H --> I[사용자 승인]
    I --> J[Backend: POST /complaints\n검증 후 DB 저장]
    D -->|knowledge_query| K[건물 문서 RAG]
    K --> L[answered 또는 no_evidence\n답변·citations 반환]
```

**서비스 연동 원칙**

1. Backend는 AI를 호출하기 전에 인증과 `building_id` 접근 권한을 검증한다.
2. AI에는 서비스 토큰과 필요한 최소 컨텍스트만 전달한다. 사용자 JWT·불필요한 개인정보는 전달하지 않는다.
3. AI는 민원 초안을 반환할 뿐 DB에 쓰지 않는다. AI 모델·프롬프트 변경이 민원 DB 스키마에 직접 영향을 주지 않는다.
4. 이미지에는 Backend가 검증한 저장소의 짧은 만료 URL만 사용한다.

---

## 4. API 호출 예시와 예시 응답

### 예시 1. 첫 민원 발화

```bash
curl -X POST "https://ai.internal/api/v1/ai/converse" \
  -H "Authorization: Bearer $SERVICE_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "trace_id": "01JQ7X8K2M-001",
    "conversation_id": "conv-001",
    "building_id": 1,
    "current_intent": null,
    "message": { "text": "물이 안 들어와요", "image_urls": [] },
    "conversation_history": [],
    "complaint_draft": null
  }'
```

```json
{
  "message": "AI_RESPONSE_SUCCESS",
  "data": {
    "intent": "complaint",
    "state": "collecting",
    "reply": "물이 나오지 않는 위치를 알려주세요.",
    "next_action": "ASK_USER",
    "result": {
      "complaint_draft": {
        "issue_type": "FACILITY",
        "location": null,
        "description": "세대 내 물이 나오지 않음"
      },
      "missing_fields": ["location"]
    }
  }
}
```

### 예시 2. 근거 없는 건물 정보 질의

```bash
curl -X POST "https://ai.internal/api/v1/ai/converse" \
  -H "Authorization: Bearer $SERVICE_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "trace_id": "01JQ7X8K2M-002",
    "conversation_id": "conv-002",
    "building_id": 1,
    "current_intent": null,
    "message": { "text": "단지 내 전기차 충전 요금은 얼마인가요?", "image_urls": [] },
    "conversation_history": [],
    "complaint_draft": null
  }'
```

```json
{
  "message": "AI_RESPONSE_SUCCESS",
  "data": {
    "intent": "knowledge_query",
    "state": "no_evidence",
    "reply": "현재 등록된 건물 문서에서 해당 내용을 확인하지 못했습니다. 관리자에게 문의해 주세요.",
    "next_action": "ANSWER_QUESTION",
    "result": { "citations": [] }
  }
}
```

### 계약 검증 시나리오

| 시나리오 | 기대 결과 | 실제 테스트 시 확인할 값 |
| --- | --- | --- |
| 민원 첫 발화 | `complaint / collecting` | `missing_fields`, 추가 질문 |
| 민원 정보 보완 | `complaint / ready_to_create` | 완성된 `complaint_draft`, 확인 카드 표시 |
| 근거 있는 건물 질의 | `knowledge_query / answered` | `citations`가 1개 이상 |
| 근거 없는 건물 질의 | `knowledge_query / no_evidence` | 빈 `citations`, 추정 답변 없음 |
| 빈 메시지 | `400 / INVALID_MESSAGE` | 표준 오류 형식과 `trace_id` |

> 위 호출·응답은 **설계 계약 예시**다. 실제 구현 전에는 “테스트 완료”로 표기하지 않는다. 
