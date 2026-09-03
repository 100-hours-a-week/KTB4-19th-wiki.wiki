# 모델 API 설계

### 배경과 설계 목표

집사이(zipsAI)는 관리 시스템에 익숙하지 않은 입주민과, 불완전한 민원을 반복 확인해야 하는 관리자를 위한 생활 관리 서비스다.

입주민은 “물이 안 나와요”라고 짧게 말하거나 사진만 올릴 수 있다. 이때 발생 위치·증상 등 처리에 필요한 정보가 충분하지 않으면 관리자가 다시 질문해야 하고, 민원 접수는 늦어진다. 건물 공지, 분리수거 규칙, 주차·관리 규정도 여러 문서에 흩어져 있어 입주민이 직접 필요한 정보를 찾기 어렵다.

집사이의 AI API는 입주민에게 정해진 민원 양식을 요구하는 대신, 자연어와 사진에서 필요한 정보를 단계적으로 수집해 확인 가능한 민원 초안으로 정리한다. 또한 건물 정보 질의에는 문서 근거를 함께 제공하고, 근거가 없을 때는 답변을 추정하지 않는다.

---

## 1. 설계한 API의 엔드포인트 목록과 기능 설명

### API 목록

| 구분 | Method | Endpoint | 호출 주체 | 기능 | 정상 결과 |
| --- | --- | --- | --- | --- | --- |
| **AI 대화** | `POST` | `/api/v1/ai/converse` | Service Backend | 메시지 의도를 분류하고 민원 분석 또는 RAG를 수행 | 공통 `ConverseResponse` |
| **AI 인사이트 생성** | `POST` | `/api/v1/ai/insights/generate` | Service Backend의 인사이트 배치 워커 | 매일 00:00 KST에 Backend가 집계한 후보군을 근거 기반 관리자 인사이트로 변환 | `InsightGenerationResponse` |
| **상태 확인** | `GET` | `/health` | 내부 운영 환경 | AI API와 필수 의존성의 준비 상태 확인 | `200` 또는 `503` |

---

## 2. API의 입/출력 형식

### (1) AI 대화 — `POST /api/v1/ai/converse`

#### 입력

```json
{
  "trace_id": "01JQ7X8K2M-001",
  "conversation_id": "conv-001",
  "building_id": 1,
  "current_intent": null,
  "resident_context": { "unit_id": 302 },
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
| `current_intent` | `complaint` \| `knowledge_query` \| `fallback` \| null | X | 직전 응답의 의도. 첫 턴은 `null` |
| `resident_context` | `{ unit_id: integer }` / null | X | 민원 위치 보완에만 쓰는 최소 세대 정보. 사용자 ID는 AI에 전달하지 않음 |
| `message.text` | string / null | O | 현재 사용자 텍스트. 사진만 보낼 때는 `null` |
| `message.image_urls` | string[] | O | Backend가 검증·업로드한 단기 접근 URL. 이미지가 없으면 `[]` |
| `conversation_history` | object[] | X | 최근 대화 또는 요약된 대화 맥락 |
| `complaint_draft` | object / null | X | Backend가 저장한 이전 민원 초안 |

**입력 규칙**

- `message.text`가 빈 문자열이 아니거나 `message.image_urls`가 1개 이상이어야 한다.
- `conversation_history`의 항목은 `{ "role": "user" | "assistant", "text": string }` 형식이다.
- 민원 수집 중에는 Backend가 이전 `intent`와 `complaint_draft`를 다시 전달한다.
- AI가 다른 의도로 전환해도 Backend는 기존 초안을 지우지 않으며, `intent = complaint` 응답만 현재 초안을 갱신한다.

#### 출력 — 민원 정보 수집 예시 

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
| `data.trace_id` | string | 요청의 `trace_id`를 그대로 반환 |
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

`complaint_draft`는 아래 세 필드로 구성한다. 수집 중인 필드는 `null`일 수 있으며, V1에서는 세 필드가 모두 채워져야 `ready_to_create`가 된다.

| 필드 | 타입 | 규칙 |
| --- | --- | --- |
| `issue_type` | enum / null | `FACILITY`, `CLEANLINESS`, `NOISE`, `SECURITY`, `OTHER` |
| `location` | string / null | 민원 발생 장소. 예: `302호 욕실`, `지하 1층 주차장` |
| `description` | string / null | 사용자가 말하거나 사진에서 확인한 문제 설명 |

`knowledge_query`의 `result.citations`는 아래 형식이다. `answered`에서는 1개 이상, `no_evidence`에서는 빈 배열을 반환한다.

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| `document_id` | string | 근거가 된 건물 문서 식별자 |
| `title` | string | FE에 표시할 문서 제목 |
| `excerpt` | string | 답변을 뒷받침하는 짧은 발췌문 |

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

### (2) AI 인사이트 생성 — `POST /api/v1/ai/insights/generate`

이 API는 관리자 화면이 직접 호출하지 않는다. Service Backend의 스케줄러가 **매일 12:00 KST**에 인사이트 배치 워커를 실행하고, 워커가 기간 집계 결과를 이 API에 전달한다. 민원 접수·상태 변경·해결은 RDB에만 즉시 반영되며, 인사이트에는 다음 정오 배치에서 반영된다.

#### 입력

```json
{
  "building_id": 1,
  "analysis_period": {
    "from": "2026-08-06",
    "to": "2026-09-03"
  },
  "scheduled_at": "2026-09-03T12:00:00+09:00",
  "data_version": "complaints-v42",
  "metrics": {
    "total_count": 18,
    "status_counts": { "received": 5, "in_progress": 8, "resolved": 5 },
    "issue_type_counts": [{ "issue_type": "water_supply", "count": 7 }],
    "location_counts": [{ "location": "A동 3층", "count": 4 }]
  },
  "candidates": {
    "attention": [
      {
        "candidate_id": "water-a3f",
        "kind": "URGENT",
        "location": "A동 3층",
        "issue_type": "water_supply",
        "complaint_count": 4,
        "first_created_at": "2026-09-03T11:38:00+09:00",
        "last_created_at": "2026-09-03T11:58:00+09:00",
        "source_complaint_ids": [101, 104, 109, 114]
      },
      {
        "candidate_id": "drain-a2line",
        "kind": "DELAYED",
        "location": "A타워 2라인",
        "issue_type": "drain",
        "pending_count": 3,
        "oldest_created_at": "2026-09-01T08:00:00+09:00",
        "source_complaint_ids": [91, 96, 99]
      }
    ],
    "recurring": [
      {
        "candidate_id": "drain-a2line-repeat",
        "location": "A타워 2라인",
        "issue_type": "drain",
        "occurrence_count": 5,
        "period_weeks": 6,
        "average_recurrence_days": 8,
        "trend": "INCREASING",
        "source_complaint_ids": [41, 53, 66, 79, 91]
      }
    ]
  },
  "related_resolution_cases": [
    {
      "candidate_id": "drain-a2line-repeat",
      "cause_label": "배관 막힘",
      "action_taken": "배관 세척",
      "resolved_at": "2026-07-18T14:20:00+09:00"
    }
  ]
}
```

| 필드 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| `building_id` | integer | O | 분석 대상 건물 ID |
| `analysis_period` | object | O | 이번 정오 배치가 집계한 기간 |
| `scheduled_at` | datetime | O | 배치 실행 기준 시각. 매일 `12:00:00+09:00` |
| `data_version` | string | O | 집계에 사용한 민원 데이터 버전 |
| `metrics` | object | O | Backend가 계산한 전체·상태·유형·위치 집계값 |
| `candidates.attention` | object[] | O | `URGENT` 또는 `DELAYED` 후보군 |
| `candidates.recurring` | object[] | O | 반복·증가 후보군 |
| `*.source_complaint_ids` | integer[] | O | 인사이트 근거를 추적하기 위한 민원 RDB ID 목록 |
| `related_resolution_cases` | object[] | X | 해결 완료 민원에서 가져온 원인·조치 이력 |

**입력 규칙**

- Backend가 매일 정오 전에 건물·기간·위치 후보 필터, 의미 유사 그룹화, 건수·증감률 계산을 완료한 뒤 전달한다.
- AI에는 민원 원문 전체, 입주민 식별자, 사진 URL을 전달하지 않는다.
- AI는 전달받은 후보군·해결 이력·근거 민원 ID 밖의 수치를 만들거나 확정 사실처럼 표현하지 않는다.
- 원인 문구는 연결된 해결 이력이나 에러코드 같은 근거가 있을 때만 `HYPOTHESIS` 또는 `VERIFIED`로 반환한다. 근거가 없으면 `UNAVAILABLE`이다.
- 모든 후보군이 비어 있으면 오류가 아니라 `EMPTY` 결과를 반환한다.

#### 출력

```json
{
  "message": "AI_INSIGHT_GENERATION_SUCCESS",
  "data": {
    "generation_status": "COMPLETED",
    "analyzed_at": "2026-09-03T12:00:05+09:00",
    "overview": {
      "headline": "온수 관련 민원이 지난 기간보다 증가했습니다.",
      "summary": "A동 3층에서 20분 내 온수 관련 민원 4건이 접수되었습니다."
    },
    "attention_items": [
      {
        "candidate_id": "water-a3f",
        "kind": "URGENT",
        "priority": "HIGH",
        "title": "A동 3층 온수 미공급",
        "summary": "20분 내 동일 위치 민원 4건이 접수되었습니다.",
        "recommended_action": "공용 순환 설비 점검을 확인해 주세요.",
        "evidence": [{ "metric": "complaint_count", "value": 4 }],
        "cause": { "status": "UNAVAILABLE", "text": null }
      }
    ],
    "recurring_items": [
      {
        "candidate_id": "drain-a2line-repeat",
        "title": "A타워 2라인 배수 문제",
        "summary": "6주간 5회 발생했고 평균 재발 간격은 8일입니다.",
        "trend": "INCREASING",
        "recommended_action": "배관 점검 계획을 수립해 주세요.",
        "evidence": [{ "metric": "occurrence_count", "value": 5 }],
        "cause": { "status": "HYPOTHESIS", "text": "과거 해결 이력상 배관 막힘 가능성이 있습니다." }
      }
    ],
    "meta": {
      "model_id": "qwen3-8b",
      "prompt_version": "insight-v2",
      "timing_ms": { "total": 1820 }
    }
  }
}
```

`generation_status`는 `COMPLETED` 또는 `EMPTY`다. AI FastAPI는 결과를 반환만 한다. Service Backend는 배치 시작 시 당일 `ai_insight_snapshots` 레코드를 `GENERATING`으로 생성하고(해당 ID는 AI 요청에 전달하지 않음), 응답 형식·근거 ID를 검증한 뒤 같은 레코드를 `READY` 또는 `EMPTY`로 갱신한다.

### (3) 상태 확인 — `GET /health`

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

---

## 3. 해당 API가 서비스 전체 구조에서 차지하는 역할과 연동 관계

### 서비스 구조

```mermaid
flowchart LR
    U[입주민] --> FE[Frontend\n채팅 · 사진 · 확인 카드]

    subgraph SERVICE[서비스 영역]
      BE[Service Backend\n인증 · 대화 상태 · 민원 CRUD]
      SCH[Scheduler\n매일 12:00 KST]
      IW[Insight Worker\n기간 집계 · 후보 그룹화 · Snapshot 저장]
      DB[(Service DB\n대화 · 민원 · Insight Snapshot)]
      OS[(Image Storage\n검증된 이미지)]
    end

    subgraph AI[AI 내부망]
      API[AI FastAPI\nPOST /converse · /insights/generate]
      IR[Intent Router]
      CS[Complaint Service\n민원 초안 추출]
      KS[Knowledge Service\nRAG · citations]
      IS[Insight Generator\n근거 기반 문구 생성]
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
    SCH --> IW
    DB -- 민원·해결 이력 조회 --> IW
    IW -- 집계 신호 + 근거 ID --> API
    API --> IS
    IS -- InsightGenerationResponse --> IW
    IW -- Snapshot 저장 --> DB
    BE --> FE
```

### AI 인사이트 Snapshot 흐름

```mermaid
flowchart LR
    S[Scheduler\n매일 12:00 KST] --> G0[Backend: 당일 Snapshot 생성\nGENERATING]
    G0 --> W[Insight Worker\n기간 조회 · 후보 필터 · 유사 그룹화 · 집계]
    RDB[(민원 RDB·해결 이력)] --> W
    W --> G[AI: POST /insights/generate]
    G -- 성공 --> V[Backend 응답 검증\n근거 민원 ID 확인]
    V --> SNAP[(당일 Insight Snapshot 갱신\nREADY / EMPTY)]
    G -- 오류 --> F[호출 실패]
    F --> FAIL[(당일 Snapshot 갱신\nFAILED)]
    SNAP --> UI[관리자 홈 · AI 인사이트 상세\n최신 성공 Snapshot 표시]
    FAIL --> UI
```

### 책임 경계

| 영역 | 담당 기능 | 담당하지 않는 기능 |
| --- | --- | --- |
| Frontend | 메시지 입력, 답변·근거 표시, 민원 확인 카드 표시 | 인증 판정, 민원 저장, 모델 추론 |
| Service Backend | 사용자 인증·건물 권한, 대화/초안 저장, 이미지 검증·업로드, 실제 민원 생성 | 의도 분류, RAG 답변 생성 |
| Insight Worker | 매일 12:00 KST 배치 실행, 기간 집계, 후보 필터·유사 그룹화, Snapshot 생성·저장 | 관리자 화면에 직접 응답, LLM 문구 생성 |
| AI FastAPI | 의도 분류, 민원 정보 추출, RAG 검색·답변, 근거 반환, 인사이트 문구 생성 | 사용자 권한 부여, 민원·Snapshot DB 직접 쓰기 |

이 구조에서 Frontend는 AI와 직접 통신하지 않는다. Backend가 먼저 사용자의 건물 접근 권한과 업로드 이미지를 검증한 뒤, AI에는 대화 처리에 필요한 최소 정보만 전달한다. AI의 결과도 Backend가 저장한 대화 상태와 대조한 뒤 화면에 전달하므로, 모델의 출력 형식이 바뀌어도 서비스의 인증·민원 저장 규칙이 흔들리지 않는다.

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
5. 인사이트는 민원 이벤트마다 생성하지 않는다. Scheduler가 매일 12:00 KST에 배치를 실행하고, Backend가 기간 집계·AI 응답 검증 후 당일 Snapshot을 `READY` 또는 `EMPTY`로 저장한다. 배치 실패 시 당일 실행만 `FAILED`로 기록하고, 화면에는 이전 성공 Snapshot과 분석 기준 시각을 유지한다.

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
    "resident_context": { "unit_id": 302 },
    "message": { "text": "물이 안 들어와요", "image_urls": [] },
    "conversation_history": [],
    "complaint_draft": null
  }'
```

```json
{
  "message": "AI_RESPONSE_SUCCESS",
  "data": {
    "trace_id": "01JQ7X8K2M-001",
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
    },
    "meta": { "model_id": "qwen3-8b", "timing_ms": { "total": 1490 } }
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
    "resident_context": null,
    "message": { "text": "단지 내 전기차 충전 요금은 얼마인가요?", "image_urls": [] },
    "conversation_history": [],
    "complaint_draft": null
  }'
```

```json
{
  "message": "AI_RESPONSE_SUCCESS",
  "data": {
    "trace_id": "01JQ7X8K2M-002",
    "intent": "knowledge_query",
    "state": "no_evidence",
    "reply": "현재 등록된 건물 문서에서 해당 내용을 확인하지 못했습니다. 관리사무소에 문의해 주세요.",
    "next_action": "ANSWER_QUESTION",
    "result": { "citations": [] },
    "meta": { "model_id": "qwen3-8b", "timing_ms": { "total": 980 } }
  }
}
```

### 예시 3. 매일 정오 인사이트 배치

```bash
curl -X POST "https://ai.internal/api/v1/ai/insights/generate" \
  -H "Authorization: Bearer $SERVICE_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "building_id": 1,
    "analysis_period": {
      "from": "2026-08-06",
      "to": "2026-09-03"
    },
    "scheduled_at": "2026-09-03T12:00:00+09:00",
    "data_version": "complaints-v42",
    "metrics": { "total_count": 18 },
    "candidates": {
      "attention": [{
        "candidate_id": "water-a3f",
        "kind": "URGENT",
        "location": "A동 3층",
        "issue_type": "water_supply",
        "complaint_count": 4,
        "source_complaint_ids": [101, 104, 109, 114]
      }],
      "recurring": [{
        "candidate_id": "drain-a2line-repeat",
        "location": "A타워 2라인",
        "issue_type": "drain",
        "occurrence_count": 5,
        "period_weeks": 6,
        "average_recurrence_days": 8,
        "trend": "INCREASING",
        "source_complaint_ids": [41, 53, 66, 79, 91]
      }]
    }
  }'
```

```json
{
  "message": "AI_INSIGHT_GENERATION_SUCCESS",
  "data": {
    "generation_status": "COMPLETED",
    "analyzed_at": "2026-09-03T12:00:05+09:00",
    "overview": {
      "headline": "온수 관련 민원이 지난 기간보다 증가했습니다."
    },
    "attention_items": [
      {
        "candidate_id": "water-a3f",
        "kind": "URGENT",
        "priority": "HIGH",
        "title": "A동 3층 온수 미공급",
        "summary": "20분 내 동일 위치 민원 4건이 접수되었습니다.",
        "recommended_action": "공용 순환 설비 점검을 확인해 주세요.",
        "evidence": [{ "metric": "complaint_count", "value": 4 }]
      }
    ],
    "recurring_items": []
  }
}
```

### 계약 검증 시나리오 (구현 전)

| 시나리오 | 기대 결과 | 실제 테스트 시 확인할 값 |
| --- | --- | --- |
| 민원 첫 발화 | `complaint / collecting` | `missing_fields`, 추가 질문 |
| 민원 정보 보완 | `complaint / ready_to_create` | 완성된 `complaint_draft`, 확인 카드 표시 |
| 근거 있는 건물 질의 | `knowledge_query / answered` | `citations`가 1개 이상 |
| 근거 없는 건물 질의 | `knowledge_query / no_evidence` | 빈 `citations`, 추정 답변 없음 |
| 정오 배치 인사이트 | `COMPLETED` | `attention_items`·`recurring_items`의 근거가 입력 후보 ID와 일치 |
| 특이 민원 없음 | `EMPTY` | 모든 인사이트 배열이 비어 있으며 오류가 아님 |
| 정오 배치 실패 | `FAILED` | 당일 실패를 기록하고, 이전 성공 Snapshot과 기준 시각을 유지 |
| 빈 메시지 | `400 / INVALID_MESSAGE` | 표준 오류 형식과 `trace_id` |

> 위 호출·응답은 **설계 계약 예시**다. 
