# 모델 API 설계

### 배경과 설계 목표

집사이(zipsAI)는 입주민이 일상어와 사진으로 불편을 설명하고, 관리자는 누적 민원에서 건물 단위의 공통 이슈 후보를 확인하는 주거 관리 서비스다.

AI는 실시간 대화에서 입력을 질의·민원·추가 확인으로 분기해 건물 문서 근거를 찾아 답하거나 민원 초안을 완성한다. 또한 Backend가 정기 배치로 구성한 민원 근거 묶음을 해석해, 관리자가 확인할 공통 이슈 후보를 제안한다.

AI는 민원을 직접 접수하거나 관리 상태를 변경하지 않는다. Service Backend가 인증·대화 상태·민원 저장·Insight Snapshot 저장을 담당하고, AI FastAPI는 근거 기반 응답과 분석 결과만 반환한다.

---

## 1. 설계한 API의 엔드포인트 목록과 기능 설명

### API 엔드포인트 목록

| 구분 | Method | Endpoint | 호출 주체 | 기능 | 정상 결과 |
| --- | --- | --- | --- | --- | --- |
| 대화 진입점 | `POST` | `/api/v3/ai/converse` | Service Backend | 실시간 질의·민원·추가 확인 대화를 처리하고 다음 상태를 반환 | `ConverseResponse` |
| AI 인사이트 생성 | `POST` | `/api/v3/ai/insights/generate` | 인사이트 배치 워커 | 민원 근거 묶음에서 관리자 확인용 공통 이슈 후보를 생성 | `InsightGenerationResponse` |
| 상태 확인 | `GET` | `/health` | 로드밸런서·모니터링 | AI 서버와 필수 의존성의 준비 상태 확인 | `200` 또는 `503` |

---

## 2. API의 입력과 출력 형식

### (1) 대화 진입점 — `POST /api/v3/ai/converse`

#### 입력

```json
{
  "trace_id": "01JQ7X8K2M-001",
  "conversation_id": "conv-001",
  "building_id": 1,
  "current_route": null,
  "conversation_state": null,
  "resident_context": { "unit_id": 57 },
  "message": {
    "message_id": "msg-001",
    "text": "물이 안 들어와요",
    "image_urls": [],
    "user_action": null
  },
  "conversation_history": [],
  "complaint_draft": null
}
```

| 필드 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| `trace_id` | string | O | Backend가 AI 호출마다 생성하는 추적 ID. 응답에도 동일하게 반환 |
| `conversation_id` | string | O | 대화 이력과 진행 중인 민원 초안을 연결하는 대화 세션 ID |
| `building_id` | integer | O | RAG 문서 검색 범위와 서비스 컨텍스트를 위한 건물 ID |
| `current_route` | `complaint` \| `knowledge` \| `clarify` \| null | X | 아직 끝나지 않은 대화 흐름의 경로. 일반 질의가 끝났다면 `null` |
| `conversation_state` | `collecting` \| `action_selection` \| `guiding` \| `ready_to_confirm` \| `awaiting_inquiry_consent` \| `clarifying` \| null | X | 진행 중인 경로의 상태. `current_route=null`이면 `null` |
| `resident_context.unit_id` | integer / null | X | 인증·권한 확인 후 Backend가 주입하는 세대 식별자 |
| `message.message_id` | string | O | 이번 메시지의 Backend 저장 ID. 재시도·중복 처리와 이미지 출처 추적에 사용 |
| `message.text` | string / null | 조건부 O | 이번 턴의 사용자 텍스트 |
| `message.image_urls` | string[] | 조건부 O | 이번 턴에 새로 첨부된 이미지 URL 목록. 없으면 `[]` |
| `message.user_action` | `REQUEST_GUIDE` \| `REQUEST_REGISTER` \| null | 조건부 O | FE의 선택 버튼 입력. 일반 텍스트 입력이면 `null` |
| `conversation_history` | object[] | X | 최근 N턴 또는 요약된 대화 맥락. 현재 메시지는 넣지 않음 |
| `complaint_draft` | `ComplaintDraft` / null | X | Backend가 저장한 진행 중 민원 초안. 민원 경로에서만 전달 |

`message.text`, `message.image_urls`, `message.user_action` 중 하나 이상은 필수다. `current_route`는 직전 응답의 경로를 무조건 전달하는 값이 아니라, 아직 끝나지 않은 흐름이 있을 때만 전달한다.

#### 출력

```json
{
  "message": "ai_response_success",
  "data": {
    "route": "complaint",
    "requested_action": "register",
    "next_state": "ready_to_confirm",
    "reply": "A동 3층 욕실의 단수 민원으로 접수할까요?",
    "result": {
      "draft_patch": {
        "issue_type": "water_supply",
        "location": "A동 3층 욕실",
        "symptom": "온수가 나오지 않음"
      },
      "missing_fields": [],
      "citations": [],
      "has_sufficient_evidence": null,
      "image_analysis": null
    },
    "trace_id": "01JQ7X8K2M-001",
    "meta": {
      "model": "gemini-2.5-flash-lite",
      "timing_ms": 842
    }
  }
}
```

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| `route` | `complaint` \| `knowledge` \| `clarify` | AI가 처리한 현재 경로 |
| `requested_action` | `guide` \| `register` \| `unknown` \| null | 사용자가 선택했거나 AI가 파악한 요청 목적 |
| `next_state` | 상태 enum / null | Backend가 다음 턴에 전달할 대화 상태 |
| `reply` | string | FE에 표시할 응답 문구 |
| `result.draft_patch` | object / null | 기존 `complaint_draft`에 병합할 변경분 |
| `result.missing_fields` | string[] | 민원 접수 전 추가로 받아야 하는 필드 |
| `result.citations` | array | 질의 답변에 사용한 건물 문서 근거 |
| `result.has_sufficient_evidence` | boolean / null | 질의 답변 근거의 충분성 |
| `result.image_analysis` | object / null | 사진이 있는 경우의 증상·위험 신호·OCR 관찰 결과 |
| `trace_id` | string | 요청과 동일한 추적 ID |

#### 대화 상태 규칙

| 상황 | `route` | `next_state` | Backend 처리 |
| --- | --- | --- | --- |
| 민원 필수 정보가 부족함 | `complaint` | `collecting` | `draft_patch`를 저장하고 부족한 정보만 재질문 |
| 안내·접수 목적 확인 | `complaint` | `action_selection` | 선택 버튼 표시 |
| 근거 기반 안내 제공 | `complaint` 또는 `knowledge` | `guiding` 또는 `null` | 안내와 `citations` 표시 |
| 민원 초안 완성 | `complaint` | `ready_to_confirm` | 접수 확인 카드 표시 |
| 질의 근거 부족 | `clarify` | `awaiting_inquiry_consent` | 추가 확인 또는 민원 전환 동의 요청 |
| 입력 의도 불명확 | `clarify` | `clarifying` | 짧은 확인 질문 표시 |

AI는 민원 접수·상태 변경·알림 발송을 실행하지 않는다. 사용자가 접수를 확정하면 Backend가 민원을 저장하고 진행 중인 대화 상태를 종료한다.

---

### (2) AI 인사이트 생성 — `POST /api/v3/ai/insights/generate`

#### 입력

```json
{
  "building_id": 1,
  "data_as_of": "2026-09-03T23:59:59+09:00",
  "periods": {
    "recent_7d": {
      "from": "2026-08-28T00:00:00+09:00",
      "to": "2026-09-03T23:59:59+09:00",
      "complaints": [
        {
          "complaint_id": 41,
          "location": "A동 2라인 302호 욕실",
          "issue_type": "drain",
          "description": "세면대 물이 천천히 내려가고 배수구 주변에 물이 고입니다.",
          "image_observation": "배수구 주변 물 고임",
          "created_at": "2026-09-01T10:00:00+09:00"
        },
        {
          "complaint_id": 53,
          "location": "A동 2라인 402호 욕실",
          "issue_type": "drain",
          "description": "욕실 배수구 물이 고여 잘 빠지지 않습니다.",
          "image_observation": null,
          "created_at": "2026-09-02T14:40:00+09:00"
        }
      ]
    },
    "previous_7d": {
      "from": "2026-08-21T00:00:00+09:00",
      "to": "2026-08-27T23:59:59+09:00",
      "complaints": []
    }
  },
  "resolution_history": {
    "from": "2026-07-01T00:00:00+09:00",
    "to": "2026-09-03T23:59:59+09:00",
    "cases": []
  }
}
```

| 필드 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| `building_id` | integer | O | 인사이트를 생성할 건물 ID |
| `data_as_of` | ISO-8601 datetime | O | 이번 분석에 포함된 데이터의 최신 기준 시각 |
| `periods` | object | O | AI가 비교·해석할 두 기간의 민원 데이터 |
| `periods.recent_7d` | object | O | 최근 완료된 7일간의 민원 데이터 |
| `periods.previous_7d` | object | O | `recent_7d` 바로 이전의 완료된 7일간 민원 데이터. 최근 기간과 동일한 길이로 구성 |
| `periods.*.from`, `periods.*.to` | ISO-8601 datetime | O | 각 분석 기간의 시작·종료 시각 |
| `periods.*.complaints` | `ComplaintRecord[]` | O | 해당 기간에 접수된 민원 기록 목록 |
| `complaints[].complaint_id` | integer | O | 원본 민원 ID |
| `complaints[].location` | string / null | O | 민원 발생 위치 |
| `complaints[].issue_type` | string / null | O | V1 민원 구조화 결과의 유형 |
| `complaints[].description` | string | O | 개인정보를 마스킹한 민원 내용 또는 증상 설명 |
| `complaints[].image_observation` | string / null | O | VLM이 관찰한 증상·에러코드. 없으면 `null` |
| `complaints[].created_at` | ISO-8601 datetime | O | 민원 접수 시각 |
| `resolution_history` | object | X | 과거 해결 완료 민원의 참고 이력. 사례가 없으면 `cases: []` |
| `resolution_history.from`, `resolution_history.to` | ISO-8601 datetime | X | 해결 이력 조회 기간 |
| `resolution_history.cases` | `ResolutionCase[]` | X | 관련 해결 사례 목록 |
| `cases[].resolution_case_id` | integer | X | 해결 사례 ID |
| `cases[].source_complaint_id` | integer | X | 해결된 원본 민원 ID |
| `cases[].location`, `cases[].issue_type` | string / null | X | 해결 사례의 위치와 민원 유형 |
| `cases[].resolution_summary`, `cases[].action_taken` | string / null | X | 해결 내용 요약과 실제 조치 |
| `cases[].resolved_at` | ISO-8601 datetime | X | 해결 완료 시각 |

Backend는 Service RDB에서 최근 완료된 7일과 그 직전 7일의 민원 데이터를 구성하고, 관련 해결 이력을 함께 전달한다. AI FastAPI는 전체 RDB를 직접 조회하지 않고 요청에 포함된 기간 데이터와 해결 이력만 해석한다. 단순 건수·유형별 집계는 Backend가 담당하고, AI는 기간 간 변화와 서로 다른 민원 표현·사진 관찰·과거 해결 이력 사이의 관리 맥락을 설명한다.

#### 출력

```json
{
  "insights": [
    {
      "insight_type": "POSSIBLE_COMMON_ISSUE",
      "title": "A동 2라인 배수 관련 민원을 함께 확인해 보세요",
      "finding": "서로 다른 세대에서 배수 지연 및 물 고임 증상이 관찰되었습니다.",
      "why_it_matters": "개별 세대 문제가 아니라 공용 배관 영향 가능성도 확인할 필요가 있습니다.",
      "evidence": [41, 53],
      "suggested_follow_up": "해당 라인의 공용 배관 및 최근 점검 이력을 확인해 보세요.",
      "certainty": "REQUIRES_VERIFICATION"
    }
  ]
}
```

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| `insight_type` | `POSSIBLE_COMMON_ISSUE` | 확인이 필요한 공통 이슈 후보 |
| `title` | string | 관리자 목록에 표시할 제목 |
| `finding` | string | 두 기간의 민원과 해결 이력에서 관찰된 패턴 |
| `why_it_matters` | string | 관리자가 확인해야 하는 이유 |
| `evidence` | integer[] | 입력 `periods.*.complaints`에 포함된 원본 민원 ID만 사용 |
| `suggested_follow_up` | string | 관리자 확인을 위한 다음 제안 |
| `certainty` | `REQUIRES_VERIFICATION` | 원인·수리 필요 여부를 확정하지 않는 확인 필요 상태 |

AI는 ‘공용 배관 영향 가능성’, ‘재점검 필요’처럼 검증 가능한 가설만 제시한다. `suggested_follow_up`은 제안일 뿐이며 민원 상태 변경·공지 발송·알림 전송을 자동으로 실행하지 않는다.

---

### (3) 상태 확인 — `GET /health`

#### 입력

요청 본문 없음

#### 출력

```json
{
  "message": "ok",
  "data": {
    "model": "gemini-2.5-flash-lite",
    "vector_store": "ready",
    "llm": "ready",
    "prompt_version": "v1.2"
  }
}
```

`/health`는 대화 요청 전에 매번 호출하는 API가 아니다. 배포 환경의 로드밸런서와 모니터링이 AI 서버가 요청을 받을 준비가 되었는지 확인하기 위해 호출한다. 모델 또는 Vector DB 의존성이 준비되지 않으면 `503`을 반환한다.

---

## 3. 서비스 전체 구조에서의 역할과 연동 관계

```mermaid
flowchart TB
  FE[Frontend\n입주민 대화 · 관리자 AI 인사이트]
  BE[Service Backend\n인증 · 대화 이력 · 민원/해결 이력 · Snapshot 저장]
  RDB[(Service RDB\n민원 · 사진 메타데이터 · 상태 · 해결 이력)]
  VDB[(Knowledge VDB\n건물 규정 · 공지 · 시설 안내)]
  AI[AI FastAPI\nPOST /api/v3/ai/converse]
  RAG[질의 처리\n건물 사실 조회 · 문서 RAG]
  CA[민원 처리\n대화 상태 · 사진 분석 · 민원 초안]
  SCHED[Scheduler\n매일 12:00 KST]
  PERIOD[Backend\n최근 7일·직전 7일 데이터 구성\n해결 이력 조회]
  INSIGHT[AI FastAPI\nPOST /api/v3/ai/insights/generate]
  SNAP[(Insight Snapshot\nGENERATING · READY · EMPTY · FAILED)]

  FE --> BE
  BE -->|대화 한 턴| AI
  AI --> RAG
  AI --> CA
  RAG -->|문서 검색| VDB
  AI -->|route · next_state · draft_patch · citations| BE
  BE -->|사용자 접수 확인 후 저장| RDB

  SCHED --> PERIOD
  RDB --> PERIOD
  PERIOD -->|분석할 변화가 있을 때만| INSIGHT
  PERIOD -->|호출 전 생성| SNAP
  INSIGHT -->|인사이트 후보| PERIOD
  PERIOD -->|검증 후 READY/EMPTY/FAILED 저장| SNAP
  SNAP -->|최신 성공 Snapshot 조회| BE
  BE --> FE
```

### 정기 인사이트와 Snapshot 흐름

인사이트 생성은 새 민원이 들어올 때마다 실행하지 않는다. 스케줄러가 매일 `12:00 KST`에 실행되면 Backend가 분석 기준 시각(`data_as_of`)을 정하고, 최근 완료된 7일과 그 직전 완료된 7일의 민원 데이터를 구성한다. 필요하면 관련 해결 이력도 함께 조회한다.

| 순서 | 담당 | 처리 |
| --- | --- | --- |
| 1 | Scheduler | 매일 12:00 KST에 인사이트 배치 시작 |
| 2 | Backend | 최근 7일·직전 7일 민원과 해결 이력을 구성하고 분석할 변화가 있는지 확인 |
| 3 | Backend | 유의미한 변화가 있는 경우에만 `GENERATING` Snapshot 생성 |
| 4 | AI FastAPI | 전달받은 두 기간의 민원과 해결 이력만 바탕으로 공통 이슈 후보 생성 |
| 5 | Backend | 응답의 근거 ID·형식·확인 필요 문구 검증 |
| 6 | Backend | 같은 Snapshot에 `READY` 또는 `EMPTY` 저장. 호출 실패 시 `FAILED` |
| 7 | 관리자 화면 | 최신 성공 Snapshot의 인사이트와 `data_as_of`, `analyzed_at` 표시 |

분석할 변화가 없으면 AI API를 호출하지 않는다. Backend는 `EMPTY` Snapshot을 생성하거나 이전 최신 성공 Snapshot을 유지한다. Snapshot ID는 AI 요청 본문으로 전달하지 않는다.

---

## 4. API 호출 예시와 예시 응답

### (1) 민원 접수 확인 전 대화

```http
POST /api/v3/ai/converse
Content-Type: application/json
```

```json
{
  "trace_id": "tr-20260903-001",
  "conversation_id": "conv-302-01",
  "building_id": 1,
  "current_route": "complaint",
  "conversation_state": "collecting",
  "resident_context": { "unit_id": 57 },
  "message": {
    "message_id": "msg-002",
    "text": "A동 3층 욕실이고 아침부터 온수가 안 나와요.",
    "image_urls": [],
    "user_action": null
  },
  "conversation_history": [],
  "complaint_draft": { "issue_type": "water_supply" }
}
```

```json
{
  "message": "ai_response_success",
  "data": {
    "route": "complaint",
    "requested_action": "register",
    "next_state": "ready_to_confirm",
    "reply": "A동 3층 욕실의 온수 미공급 민원으로 접수할까요?",
    "result": {
      "draft_patch": {
        "location": "A동 3층 욕실",
        "symptom": "아침부터 온수가 나오지 않음"
      },
      "missing_fields": [],
      "citations": [],
      "has_sufficient_evidence": null,
      "image_analysis": null
    },
    "trace_id": "tr-20260903-001",
    "meta": {}
  }
}
```

### (2) 건물 정보 질의

```json
{
  "trace_id": "tr-20260903-002",
  "conversation_id": "conv-302-02",
  "building_id": 1,
  "current_route": null,
  "conversation_state": null,
  "resident_context": { "unit_id": 57 },
  "message": {
    "message_id": "msg-003",
    "text": "분리수거는 언제 해요?",
    "image_urls": [],
    "user_action": null
  },
  "conversation_history": [],
  "complaint_draft": null
}
```

```json
{
  "message": "ai_response_success",
  "data": {
    "route": "knowledge",
    "requested_action": null,
    "next_state": null,
    "reply": "분리수거는 화요일과 금요일 저녁 6시부터 9시까지입니다.",
    "result": {
      "draft_patch": null,
      "missing_fields": [],
      "citations": [
        {
          "document_id": "building-guide-12",
          "title": "생활 안내 - 분리수거",
          "snippet": "화요일·금요일 18:00~21:00"
        }
      ],
      "has_sufficient_evidence": true,
      "image_analysis": null
    },
    "trace_id": "tr-20260903-002",
    "meta": {}
  }
}
```

### (3) 정기 인사이트 생성

스케줄러가 매일 00:00 KST에 배치를 실행한다. Backend가 근거 묶음의 신규·유의미한 변경을 확인한 경우에만 다음 요청을 전송한다.

```http
POST /api/v3/ai/insights/generate
Content-Type: application/json
```

```json
{
  "building_id": 1,
  "data_as_of": "2026-09-03T23:59:59+09:00",
  "evidence_bundles": [
    {
      "bundle_id": "drain-line-a2",
      "retrieval_reason": "same_building + nearby_location + semantic_similarity",
      "source_complaints": [
        {
          "complaint_id": 41,
          "location": "A동 2라인 302호 욕실",
          "issue_type": "drain",
          "summary": "세면대 물이 천천히 내려감",
          "image_observation": "배수구 주변 물 고임",
          "created_at": "2026-08-23T10:00:00+09:00"
        },
        {
          "complaint_id": 53,
          "location": "A동 2라인 402호 욕실",
          "issue_type": "drain",
          "summary": "욕실 배수구 물이 고임",
          "image_observation": null,
          "created_at": "2026-08-29T14:40:00+09:00"
        }
      ],
      "related_resolution_cases": []
    }
  ]
}
```

```json
{
  "insights": [
    {
      "insight_type": "POSSIBLE_COMMON_ISSUE",
      "title": "A동 2라인 배수 관련 민원을 함께 확인해 보세요",
      "finding": "서로 다른 세대에서 배수 지연 및 물 고임 증상이 관찰되었습니다.",
      "why_it_matters": "개별 세대 문제가 아니라 공용 배관 영향 가능성도 확인할 필요가 있습니다.",
      "evidence": [41, 53],
      "suggested_follow_up": "해당 라인의 공용 배관 및 최근 점검 이력을 확인해 보세요.",
      "certainty": "REQUIRES_VERIFICATION"
    }
  ]
}
```

### 계약 검증 항목

| 구분 | 확인 항목 |
| --- | --- |
| 대화 | `message`의 텍스트·이미지·버튼 입력 중 하나가 없으면 `400` |
| 대화 | `current_route=null`일 때 `conversation_state`가 있으면 `400` |
| 대화 | 응답의 `trace_id`가 요청과 다르면 실패 |
| 인사이트 | `evidence_bundles`가 비어 있으면 Backend는 AI API를 호출하지 않음 |
| 인사이트 | 반환된 `evidence`가 요청의 `source_complaints[].complaint_id` 밖의 ID를 포함하면 검증 실패 |
| 인사이트 | `certainty`가 `REQUIRES_VERIFICATION`이 아니면 검증 실패 |
| 상태 확인 | 모델 또는 Vector DB가 준비되지 않으면 `/health`는 `503` |

> 위 호출·응답은 **설계 계약 예시**다. 
