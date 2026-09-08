# 모델 API 설계

📌 [API 시트 바로가기](https://docs.google.com/spreadsheets/d/1cH46jgYsVJIX3xnDq0lcsgSERN3DW_JDxrSUiAB3urA/edit?usp=sharing)

### 배경과 설계 목표

집사이(zipsAI)는 입주민이 채팅으로 불편을 설명하면, AI가 건물 문서 기반 안내 또는 민원 초안 작성을 돕고 관리자가 민원을 확인·처리하는 주거 관리 서비스다.

AI는 근거 기반 응답과 분석 결과만 반환한다. 민원 저장, 상태 변경, 알림, 책임·비용 판단은 백엔드와 관리자가 담당한다. 이 문서는 AI 내부 요청·응답 계약을 정의한다.

## 1. API 엔드포인트와 역할

| 구분 | Method | Endpoint | 호출 주체 | 역할 |
| --- | --- | --- | --- | --- |
| 대화 진입점 | `POST` | `/api/v3/ai/converse` | 백엔드 | 실시간 질의·민원·추가 확인 대화 처리 |
| 인사이트 생성 | `POST` | `/api/v3/ai/insights/generate` | 인사이트 배치 워커 | 민원 DB를 바탕으로 AI 인사이트 생성 |
| 상태 확인 | `GET` | `/health` | 로드밸런서·모니터링 | AI와 필수 의존성의 준비 상태 확인 |

`/converse`는 입주민이 기다리는 동기 요청이다. `/insights/generate`는 매일 `05:00 KST`에 실행되는 배치 경로이며, 백엔드가 최근 2주간의 민원 정보를 구성해 전달한다.

## 2. API 입/출력 계약

### 응답 표현 규칙

- 각 엔드포인트에는 대표적인 **`200 OK` 성공 응답**만 JSON 예시로 제시한다.
- 성공 응답 예시 아래에는 `필드 / 타입 / 필수 / 설명` 표를 두어 출력 스키마를 명시한다.
- 오류 응답은 엔드포인트마다 JSON을 반복하지 않고, [2-4. 응답 상태 코드 및 오류 처리](#2-4-응답-상태-코드-및-오류-처리)에서 공통 형식과 엔드포인트별 상태 코드를 정의한다.

### 2-1. 대화 진입점 — `POST /api/v3/ai/converse`

#### 요청 예시

```json
{
  "building_id": 1,
  "resident_context": {
    "unit_id": 57,
    "resident_id": "linda"
  },
  "conversation_id": "conv-001",
  "trace_id": "conv-001-003",
  "current_route": "complaint",
  "conversation_state": "action_selection",
  "message": {
    "message_id": "msg-003",
    "text": null,
    "image_urls": [],
    "user_action": "REQUEST_REGISTER"
  },
  "conversation_history": [
    {
      "role": "user",
      "content": "A동 3층 욕실인데 아침부터 온수가 안 나와요."
    },
    {
      "role": "assistant",
      "content": "해당 내용으로 민원을 접수할까요?"
    }
  ],
  "complaint_draft": {
    "issue_type": "water_supply",
    "location": "A동 3층 욕실",
    "symptom": "아침부터 온수가 나오지 않음",
    "occurred_at": "2026-09-07T07:30:00+09:00",
    "image_urls": []
  }
}
```

| 필드 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| `building_id` | integer | O | 건물 문서 검색 범위와 서비스 컨텍스트를 위한 건물 ID |
| `resident_context.unit_id` | integer | O | 백엔드 DB의 세대 식별자 |
| `resident_context.resident_id` | string | O | 백엔드 DB의 입주민 식별자 |
| `conversation_id` | string | O | 대화 이력과 진행 중인 민원 초안을 연결하는 세션 ID |
| `trace_id` | string | O | 백엔드가 호출마다 생성하는 요청 추적 ID. 응답에도 동일하게 반환 |
| `current_route` | `complaint` \| `knowledge` \| `clarify` \| null | X | 진행 중인 흐름의 경로. 진행 중인 흐름이 없으면 null |
| `conversation_state` | string \| null | X | `collecting`, `action_selection`, `guiding`, `ready_to_confirm`, `awaiting_inquiry_consent`, `clarifying` 중 하나 |
| `message.message_id` | string | O | 이번 메시지의 백엔드 저장 ID. 재시도·중복 처리 기준 |
| `message.text` | string \| null | 조건부 | 이번 턴의 사용자 텍스트 |
| `message.image_urls` | array&lt;string&gt; | 조건부 | 이번 턴에 새로 첨부한 검증된 이미지 URL 목록 |
| `message.user_action` | `REQUEST_GUIDE` \| `REQUEST_REGISTER` \| null | 조건부 | FE 버튼으로 전달한 사용자 선택 |
| `conversation_history` | array&lt;object&gt; | X | 이전 대화의 `role`(`user` 또는 `assistant`)과 `content` 목록 |
| `complaint_draft` | object \| null | X | 지금까지 수집한 민원 초안 |
| `complaint_draft.issue_type` | string \| null | X | `water_supply`, `drain`, `leak`, `heating`, `electricity`, `mold`, `pest`, `facility`, `noise`, `other` 중 하나 |
| `complaint_draft.location` | string \| null | X | 민원 발생 위치 |
| `complaint_draft.symptom` | string \| null | X | 입주민이 설명한 증상 |
| `complaint_draft.occurred_at` | string \| null | X | ISO-8601 형식의 발생·인지 시각 |
| `complaint_draft.image_urls` | array&lt;string&gt; | X | 민원에 연결된 이미지 URL 목록 |

`current_route`는 직전 응답의 경로를 무조건 전달하는 값이 아니다. 아직 끝나지 않은 흐름이 있을 때만 전달하며, `current_route`가 `null`이면 `conversation_state`도 `null`이어야 한다.

#### 성공 응답 예시 — `200 OK`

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
    "trace_id": "conv-001-003",
    "meta": {
      "model": "gpt-5-nano",
      "timing_ms": 842
    }
  }
}
```

| 필드 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| `message` | string | O | 성공 시 `ai_response_success` |
| `data` | object | O | 대화 처리 결과 객체 |
| `data.route` | string | O | 현재 경로: `complaint`, `knowledge`, `clarify` |
| `data.requested_action` | string \| null | O | 사용자 목적: `guide`, `register`, `unknown`, `null` |
| `data.next_state` | string \| null | O | 다음 턴 상태. 대화가 종료되면 `null` |
| `data.reply` | string | O | FE에 표시할 응답 문구 |
| `data.result` | object | O | 경로별 결과. 민원은 `draft_patch`, `missing_fields`, `image_analysis`; 질의는 `citations`, `has_sufficient_evidence`를 사용 |
| `data.trace_id` | string | O | 요청과 동일한 추적 ID |
| `data.meta` | object | O | 관측 정보. `model`(모델 식별자), `timing_ms`(처리 시간)를 포함 |

AI는 민원 접수·상태 변경·알림 발송을 실행하지 않는다. 사용자가 접수를 확정하면 백엔드가 민원을 저장하고 진행 중인 대화 상태를 종료한다.

<details>
<summary><h4>V1 민원 택소노미 보기</h4></summary>

| `issue_type` | 포함 기준 |
| --- | --- |
| `water_supply` | 단수, 수압 저하, 온수 미공급 등 급수 문제 |
| `drain` | 배수 지연, 막힘, 역류 등 배수 문제 |
| `leak` | 천장·벽·바닥의 물 샘, 누수, 물 고임 |
| `heating` | 난방 미작동, 보일러 난방 문제 |
| `electricity` | 정전, 조명·콘센트 등 전기 설비 문제 |
| `mold` | 곰팡이, 결로 |
| `pest` | 바퀴벌레 등 해충 출몰 |
| `facility` | 엘리베이터, 공동 현관, 주차장 등 공용시설 문제 |
| `noise` | 층간소음, 공사 소음 |
| `other` | 분류 불가 또는 정보 부족 |

AI는 민원 원문을 자유로운 유형명으로 분류하지 않는다. 분류가 어렵거나 정보가 부족하면 `other`를 사용하며 새로운 유형명을 임의로 생성하지 않는다.

</details>

### 2-2. 인사이트 생성 — `POST /api/v3/ai/insights/generate`

백엔드는 매일 `05:00 KST`에 최근 완료된 7일과 그 직전 7일의 민원을 구성한다. 같은 건물 안에서 민원 임베딩을 활용해 관련 해결 이력을 찾을 수 있으나, AI API의 공식 입력은 아래 `periods`와 `resolution_history`다.

#### 요청 예시

```json
{
  "building_id": 1,
  "data_as_of": "2026-09-04T04:59:59+09:00",
  "periods": {
    "recent_7d": {
      "from": "2026-08-28T05:00:00+09:00",
      "to": "2026-09-04T04:59:59+09:00",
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
      "from": "2026-08-21T05:00:00+09:00",
      "to": "2026-08-28T04:59:59+09:00",
      "complaints": [
        {
          "complaint_id": 29,
          "location": "A동 2라인 202호 욕실",
          "issue_type": "drain",
          "description": "세면대 물이 잘 내려가지 않습니다.",
          "image_observation": null,
          "created_at": "2026-08-24T16:20:00+09:00"
        }
      ]
    }
  },
  "resolution_history": {
    "from": "2026-07-01T05:00:00+09:00",
    "to": "2026-09-04T04:59:59+09:00",
    "cases": [
      {
        "resolution_case_id": 12,
        "source_complaint_id": 8,
        "location": "A동 2라인",
        "issue_type": "drain",
        "resolution_summary": "공용 배관 점검 후 이물질을 제거했습니다.",
        "action_taken": "A동 2라인 공용 배관 세척 및 배수 상태 점검",
        "resolved_at": "2026-07-18T15:30:00+09:00"
      }
    ]
  }
}
```

| 필드 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| `building_id` | integer | O | 분석 대상 건물 ID |
| `data_as_of` | string | O | 분석 데이터의 최신 기준 시각. ISO-8601 형식 |
| `periods.recent_7d` | object | O | 최근 완료된 7일의 민원 데이터 |
| `periods.previous_7d` | object | O | 최근 7일 바로 이전의 같은 길이 기간 |
| `periods.*.from`, `periods.*.to` | string | O | ISO-8601 형식의 분석 기간 시작·종료 시각 |
| `periods.*.complaints` | array&lt;object&gt; | O | 해당 기간의 민원 목록. 민원이 없으면 빈 배열 |
| `periods.*.complaints.complaint_id` | integer | O | 원본 민원 ID |
| `periods.*.complaints.location` | string \| null | O | 민원 발생 위치 |
| `periods.*.complaints.issue_type` | string \| null | O | V1 민원 구조화 유형 |
| `periods.*.complaints.description` | string | O | 개인정보를 마스킹한 민원 내용 또는 증상 설명 |
| `periods.*.complaints.image_observation` | string \| null | O | VLM이 관찰한 증상·에러 코드 |
| `periods.*.complaints.created_at` | string | O | ISO-8601 형식의 민원 접수 시각 |
| `resolution_history` | object | X | 관련 과거 해결 이력 |
| `resolution_history.cases` | array&lt;object&gt; | X | 관련 해결 사례 목록. 없으면 빈 배열 |
| `resolution_history.cases.*` | integer \| string \| null | X | 해결 사례 ID, 원본 민원 ID, 위치, 유형, 해결 요약, 실제 조치, 해결 시각 |

백엔드는 단순 건수·유형별 집계와 관련 해결 이력 선별을 담당한다. AI는 전달받은 두 기간의 민원과 해결 이력만 해석해, 관리자가 확인할 공통 이슈 후보를 제안한다.

#### 성공 응답 예시 — `200 OK`

```json
{
  "insights": [
    {
      "insight_type": "INCREASING_ISSUE",
      "title": "A동 2라인 배수 민원이 증가했어요",
      "finding": "최근 7일 A동 2라인에서 배수 관련 민원이 2건 접수되어, 이전 7일의 1건보다 1건 증가했습니다.",
      "why_it_matters": "서로 다른 세대에서 유사한 배수 증상이 발생해 공용 배관 영향 여부를 확인할 필요가 있습니다.",
      "metrics": {
        "recent_count": 2,
        "previous_count": 1,
        "delta_count": 1,
        "distinct_unit_count": 2
      },
      "evidence": [29, 41, 53],
      "suggested_follow_up": "A동 2라인의 공용 배관과 최근 점검 이력을 확인해 보세요.",
      "certainty": "REQUIRES_VERIFICATION"
    }
  ]
}
```

| 필드 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| `insights` | array&lt;object&gt; | O | 생성된 인사이트 목록. 생성할 인사이트가 없으면 빈 배열 |
| `insights[].insight_type` | string | O | V1 허용값: `INCREASING_ISSUE` |
| `insights[].title` | string | O | 관리자 목록에 표시할 제목 |
| `insights[].finding` | string | O | 두 기간을 비교해 관찰한 변화 |
| `insights[].why_it_matters` | string | O | 관리자가 해당 변화를 확인해야 하는 이유 |
| `insights[].metrics` | object | O | 검증 가능한 수치. `recent_count`, `previous_count`, `delta_count`, `distinct_unit_count`를 포함 |
| `insights[].evidence` | array&lt;integer&gt; | O | 요청의 기간별 민원에 포함된 `complaint_id` 목록 |
| `insights[].suggested_follow_up` | string | O | 관리자가 확인할 다음 작업 제안 |
| `insights[].certainty` | string | O | V1 허용값: `REQUIRES_VERIFICATION`. 원인·수리 필요 여부를 확정하지 않는 후보 상태 |

`evidence`에는 요청의 기간별 민원에 포함된 `complaint_id`만 담을 수 있다. AI는 원인·수리 필요 여부를 확정하지 않고, `REQUIRES_VERIFICATION` 상태의 후보와 다음 확인 작업만 반환한다.

### 2-3. 상태 확인 — `GET /health`

#### 성공 응답 예시 — `200 OK`

```json
{
  "message": "ok",
  "data": {
    "ai_service": "ready",
    "vector_store": "ready",
    "models": "ready",
    "prompt_version": "v1.2"
  }
}
```

| 필드 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| `message` | string | O | 준비 완료 시 `ok` |
| `data` | object | O | `ai_service`, `vector_store`, `models`의 준비 상태(`ready`)와 `prompt_version`을 포함 |

`/health`는 대화 요청 전에 호출하는 API가 아니다. 로드밸런서와 모니터링이 AI와 Vector DB 의존성의 준비 상태를 확인하며, 준비되지 않은 경우 `503`을 반환한다.

### 2-4. 응답 상태 코드 및 오류 처리

`200 OK`는 오류가 없는 성공 응답이므로 각 엔드포인트의 성공 응답 예시에 포함한다. 이 절에서는 오류 응답 상태 코드와 공통 오류 형식을 정의한다.

오류 발생 시 `trace_id`를 포함한 아래 공통 형식으로 응답한다. `retry_after_seconds`는 `429` 응답에서만 포함한다.

```json
{
  "message": "ai_response_error",
  "error": {
    "code": "MODEL_RATE_LIMITED",
    "detail": "모델 호출 한도를 초과했습니다.",
    "retryable": true,
    "retry_after_seconds": 30
  },
  "trace_id": "conv-001-003"
}
```

| 상태 코드 | 오류 코드 | 적용 엔드포인트 | 대표 상황 | 백엔드 처리 |
| --- | --- | --- | --- | --- |
| `400` | `MISSING_REQUIRED_FIELD` | `/converse`<br>`/insights/generate` | `building_id`, `conversation_id`, `trace_id`, `periods`, `data_as_of` 등 필수 필드가 누락되었거나 본문 JSON 문법이 올바르지 않다. `message.text`, `image_urls`, `user_action`이 모두 비어 있다. | 재시도하지 않는다. 백엔드의 요청 생성·직렬화·입력 검증 로직을 수정한다. |
| `422` | `VALIDATION_FAILED` | `/converse`<br>`/insights/generate` | 경로·상태 조합이 맞지 않거나 허용되지 않은 `user_action`·`issue_type`이 전달되었다. 비교 기간 길이가 다르거나 `created_at`이 `data_as_of`보다 미래다. 두 기간의 민원이 모두 비어 있는데 인사이트 API를 호출했다. | 재시도하지 않는다. 백엔드가 계약 위반 요청을 생성하지 않도록 검증한다. |
| `429` | `MODEL_RATE_LIMITED` | `/converse`<br>`/insights/generate` | 외부 모델 제공자의 호출 한도를 초과했다. 입주민의 연속 대화 또는 여러 건물의 인사이트 배치에서 발생할 수 있다. | `retry_after_seconds` 이후 재시도한다. 백엔드의 `TOO_MANY_REQUESTS`와 구분한다. |
| `502` | `MODEL_UPSTREAM_ERROR` | `/converse`<br>`/insights/generate` | 외부 LLM/VLM 또는 Vector DB 호출이 실패했거나 유효하지 않은 응답을 반환했다. | 일시 장애로 보고 제한적으로 재시도한다. 인사이트는 Snapshot을 `FAILED`로 기록하고 기존 `READY` 결과를 유지한다. |
| `503` | `DEPENDENCY_NOT_READY` | `/converse`<br>`/insights/generate`<br>`/health` | 모델 또는 Vector DB가 준비되지 않았다. | 로드밸런서는 해당 AI 인스턴스로 트래픽을 보내지 않는다. 준비 상태가 회복된 뒤 재시도한다. |
| `504` | `MODEL_TIMEOUT` | `/converse`<br>`/insights/generate` | 모델 추론 또는 문서 검색이 제한 시간을 초과했다. | 제한적으로 재시도한다. 대화 요청은 지연 안내를 제공하고, 인사이트는 Snapshot을 `FAILED`로 기록한다. |
| `500` | `INTERNAL_SERVER_ERROR` | `/converse`<br>`/insights/generate` | 프롬프트 조립, 컨텍스트 구성, 응답 형식 변환 등 AI 서비스 내부 처리에서 예외가 발생했다. | `trace_id`로 로그를 추적한다. 자동 재시도하지 않고 오류를 기록·수정한다. |

입주민의 빈 메시지는 백엔드의 메시지 전송 API에서 먼저 차단한다. 따라서 AI 서비스의 `400 MISSING_REQUIRED_FIELD`는 주로 백엔드가 AI 요청을 잘못 구성했을 때 발생하는 내부 계약 오류다.

`/insights/generate`가 실패하면 백엔드는 최신 성공 Snapshot을 삭제하지 않는다. 관리자 화면은 기존 `READY` Snapshot을 유지하고, 실패한 실행은 `FAILED` 상태로 기록한다.

## 3. 서비스 전체 구조에서의 역할과 연동 관계

```mermaid
flowchart LR
  subgraph CLIENT["사용자·관리자 화면"]
    FE["Frontend<br/>입주민 대화 · 관리자 인사이트"]
  end

  subgraph SERVICE["서비스 운영 영역"]
    SCHED["Scheduler<br/>매일 05:00 KST"]
    BE["백엔드<br/>인증 · 대화 상태 · 민원 저장 · Snapshot 조회"]
    RDB[("Service RDB<br/>민원 · 해결 이력 · 민원 임베딩")]
    SNAP[("Insight Snapshot<br/>READY · EMPTY · FAILED")]
  end

  subgraph AI["AI (FastAPI) 영역"]
    CONVERSE["① POST /api/v3/ai/converse<br/>실시간 대화 API"]
    AGENT["AI Agent<br/>의도 분기 · 대화 흐름"]
    CI["Complaint Intelligence<br/>텍스트 · 사진 분석"]
    KR["Knowledge Retrieval<br/>RAG · 근거 반환"]
    INSIGHT_API["② POST /api/v3/ai/insights/generate<br/>정기 인사이트 API"]
    IA["Insight Analyzer<br/>공통 이슈 후보 생성"]

    CONVERSE --> AGENT
    AGENT --> CI
    AGENT --> KR
    INSIGHT_API --> IA
  end

  subgraph KNOWLEDGE["건물 지식 영역"]
    VDB[("Knowledge VDB<br/>규정 · 공지 · 시설 안내")]
  end

  FE -->|대화 요청| BE
  BE -->|① 동기 호출| CONVERSE
  KR -->|문서 검색| VDB
  AGENT -->|답변 · 근거 · 민원 초안| BE
  BE -->|사용자 접수 확인 후 저장| RDB

  SCHED -->|05:00 KST 배치 시작| BE
  RDB -->|최근/이전 7일 · 해결 이력 조회| BE
  BE -->|② 변화가 있을 때만 호출| INSIGHT_API
  IA -->|후보 · 근거 ID| BE
  BE -->|검증 후 저장| SNAP
  SNAP -->|최신 결과 조회| BE
  BE -->|대화 응답 · 인사이트 표시| FE

  classDef endpoint fill:#FFF3BF,stroke:#F59F00,stroke-width:3px,color:#1F2937;
  classDef backend fill:#E0F2FE,stroke:#0284C7,stroke-width:2px,color:#0F172A;
  classDef module fill:#F3E8FF,stroke:#9333EA,stroke-width:1.5px,color:#2E1065;
  classDef data fill:#DCFCE7,stroke:#16A34A,stroke-width:1.5px,color:#14532D;
  classDef trigger fill:#F1F5F9,stroke:#64748B,stroke-width:1.5px,color:#0F172A;

  class CONVERSE,INSIGHT_API endpoint;
  class BE backend;
  class AGENT,CI,KR,IA module;
  class RDB,SNAP,VDB data;
  class FE,SCHED trigger;

  style CLIENT fill:#F8FAFC,stroke:#94A3B8,stroke-width:1px
  style SERVICE fill:#EFF6FF,stroke:#60A5FA,stroke-width:2px
  style AI fill:#FFFBEB,stroke:#F59E0B,stroke-width:2px
  style KNOWLEDGE fill:#F0FDF4,stroke:#4ADE80,stroke-width:2px
```

### 정기 인사이트와 Snapshot 흐름

인사이트 생성은 새 민원이 들어올 때마다 실행하지 않는다. 스케줄러가 매일 `05:00 KST`에 실행되면 백엔드가 분석 기준 시각(`data_as_of`)을 정하고, 최근 완료된 7일과 그 직전 완료된 7일의 민원 데이터를 구성한다. 필요하면 관련 해결 이력도 함께 조회한다.

| 순서 | 담당 | 처리 |
| --- | --- | --- |
| 1 | Scheduler | 매일 `05:00 KST`에 인사이트 배치 시작 |
| 2 | 백엔드 | 최근 7일·직전 7일 민원과 해결 이력을 구성하고 분석할 변화가 있는지 확인 |
| 3 | 백엔드 | 유의미한 변화가 있는 경우에만 `GENERATING` Snapshot 생성 |
| 4 | AI FastAPI | 전달받은 두 기간의 민원과 해결 이력만 바탕으로 공통 이슈 후보 생성 |
| 5 | 백엔드 | 응답의 근거 ID·형식·확인 필요 문구 검증 |
| 6 | 백엔드 | 같은 Snapshot에 `READY` 또는 `EMPTY` 저장. 호출 실패 시 `FAILED` |
| 7 | 관리자 화면 | 최신 성공 Snapshot의 인사이트와 `data_as_of`, `analyzed_at` 표시 |

분석할 변화가 없으면 AI API를 호출하지 않는다. 백엔드는 `EMPTY` Snapshot을 생성하거나 이전 최신 성공 Snapshot을 유지한다. Snapshot ID는 AI 요청 본문으로 전달하지 않는다.

## 4. 호출 예시와 계약 검증

### 4-1. 건물 정보 질의

```http
POST /api/v3/ai/converse
Content-Type: application/json
```

```json
{
  "trace_id": "tr-20260903-002",
  "conversation_id": "conv-302-02",
  "building_id": 1,
  "current_route": null,
  "conversation_state": null,
  "resident_context": {
    "unit_id": 57,
    "resident_id": "linda"
  },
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

```http
HTTP/1.1 200 OK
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
    "meta": { "model": "gpt-5-nano", "timing_ms": 842 }
  }
}
```

### 4-2. 정기 인사이트 생성

스케줄러는 매일 `05:00 KST`에 배치를 시작한다. 백엔드가 데이터 변화를 확인한 경우에만 `periods`와 `resolution_history`를 구성해 요청한다.

```http
POST /api/v3/ai/insights/generate
Content-Type: application/json
```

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

```http
HTTP/1.1 200 OK
```

```json
{
  "insights": [
    {
      "insight_type": "INCREASING_ISSUE",
      "title": "A동 2라인 배수 민원이 증가했어요",
      "finding": "최근 7일 A동 2라인에서 배수 관련 민원이 2건 접수되어, 이전 7일의 0건보다 2건 증가했습니다.",
      "why_it_matters": "서로 다른 세대에서 유사한 배수 증상이 발생해 공용 배관 영향 여부를 확인할 필요가 있습니다.",
      "metrics": {
        "recent_count": 2,
        "previous_count": 0,
        "delta_count": 2,
        "distinct_unit_count": 2
      },
      "evidence": [41, 53],
      "suggested_follow_up": "A동 2라인의 공용 배관과 최근 점검 이력을 확인해 보세요.",
      "certainty": "REQUIRES_VERIFICATION"
    }
  ]
}
```

### 계약 검증 항목

| 구분 | 확인 항목 |
| --- | --- |
| 대화 | `message`의 텍스트·이미지·버튼 입력 중 하나가 없으면 `400` |
| 대화 | `current_route=null`인데 `conversation_state`가 있으면 `422` |
| 대화 | 응답의 `trace_id`가 요청과 다르면 실패 |
| 인사이트 | 두 분석 기간의 길이가 다르거나 `created_at`이 `data_as_of`보다 미래면 `422` |
| 인사이트 | 두 기간의 민원이 모두 비어 있으면 백엔드는 AI API를 호출하지 않음 |
| 인사이트 | 반환된 `evidence`가 요청의 기간별 `complaint_id` 밖의 ID를 포함하면 검증 실패 |
| 인사이트 | `certainty`가 `REQUIRES_VERIFICATION`이 아니면 검증 실패 |
| 상태 확인 | 모델 또는 Vector DB가 준비되지 않으면 `/health`는 `503` |

> 위 호출·응답은 설계 계약 예시다. 모델명·프롬프트 버전 등 구현 세부값은 관측 정보이며, 요청·응답 필드의 의미를 바꾸지 않는다.
