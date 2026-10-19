# 모델 API 설계

📌 [API 시트 바로가기](https://docs.google.com/spreadsheets/d/1PI4U3lwL1AtHHlWitjjKRwOFnXqX84ydxuwT-B4AOaY/edit?gid=2105638431#gid=2105638431)

### 배경과 설계 목표

집사이(zipsAI)는 입주민이 채팅으로 불편을 설명하면, AI가 건물 문서 기반 안내 또는 민원 초안 작성을 돕고 관리자가 민원을 확인·처리하는 주거 관리 서비스다.

AI는 근거 기반 응답과 분석 결과만 반환한다. 민원 저장, 상태 변경, 알림, 책임·비용 판단은 백엔드와 관리자가 담당한다. 이 문서는 AI 내부 요청·응답 계약을 정의한다.

## 1. API 엔드포인트와 역할

| 구분 | Method | Endpoint | 호출 주체 | 역할 |
| --- | --- | --- | --- | --- |
| 대화 진입점 | `POST` | `/api/v3/ai/converse` | 백엔드 | 실시간 질의·민원·추가 확인 대화 처리 |
| 문서 색인·정리 | `POST` | `/api/v3/ai/indexing/jobs` | 백엔드 | 건물 문서를 색인하고, 필요 시 유효 목록 밖의 기존 문서를 정리 |
| 인사이트 생성 | `POST` | `/api/v3/ai/insights/generate` | 인사이트 배치 워커 | 민원 DB를 바탕으로 AI 인사이트 생성 |
| 상태 확인 | `GET` | `/health` | 로드밸런서·모니터링 | AI와 필수 의존성의 준비 상태 확인 |


## 2. API 입/출력 계약

### 응답 표현 규칙

- 각 엔드포인트에는 대표 성공 응답을 제시한다. 동기 요청은 `200 OK` JSON 응답을, 문서 색인 API는 `202 Accepted` 빈 응답을 사용한다.
- 성공 응답 예시 아래에는 `필드 / 타입 / 필수 / 설명` 표를 두어 출력 스키마를 명시한다.
- 오류 응답은 엔드포인트마다 JSON을 반복하지 않고, [2-5. 응답 상태 코드 및 오류 처리](#2-5-응답-상태-코드-및-오류-처리)에서 공통 형식과 엔드포인트별 상태 코드를 정의한다.

> 문서 색인 API는 접수만 확인하고 배경에서 처리하므로, 성공 시 `202 Accepted`와 빈 본문을 반환한다.


### 2-1. 대화 진입점 — `POST /api/v3/ai/converse`

#### 1) 요청 예시

```json
{
  "building_id": 1,
  "room_no": "301",
  "resident_id": "linda",
  "conversation_id": "conv-001",
  "turn_id": "35a907db-8699-428e-b95b-387feac515a4",
  "trace_id": "e2dc059c-ddd9-4886-bf16-56504a9a38d2",
  "current_route": "complaint",
  "current_complaint_state": "collecting",
  "message": {
    "message_id": "msg-003",
    "text": "A동 3층 욕실입니다.",
    "images": []
  },
  "conversation_history": [
    {
      "message_id": "msg-001",
      "role": "user",
      "text": "세탁기 밑으로 물이 새요.",
      "images": [
        {
          "attachmentId": 123,
          "summary": "세탁기 아래 바닥에 물이 고여 있음",
          "ocrText": null
        }
      ]
    },
    {
      "message_id": "msg-002",
      "role": "assistant",
      "text": "사진은 확인했습니다. 문제가 발생한 위치를 알려주세요."
    }
  ],
  "complaint_draft": {
    "issue_type": "leak",
    "location": null,
    "symptom": "세탁기 밑으로 물이 샘",
    "occurred_at": null,
    "attachmentIds": [123]
  }
}
```

 필드 | 타입 | 필수 | 설명
 --- | --- | --- | ---
`building_id` | integer | O | 문서를 검색하고 민원을 구분할 기준이 되는 **건물 ID**.
`room_no` | string | O | 요청한 입주민 세대의 **호수**. 예: `301`, `A-301`.
`resident_id` | string | O | 요청한 **입주민의 ID**.
`conversation_id` | string | O | 같은 대화와 진행 중인 민원 초안을 묶는 **대화방(채팅) ID**.
`turn_id` | string | O | AI가 이번 메시지를 판별하는 **턴 ID**. 응답에도 같은 값을 반환해 요청과 응답을 매칭한다.
`trace_id` | string | O | 이번 호출이 속한 **넓은 범위의 로그 추적 ID**. 여러 처리 구간의 로그를 연결하며 응답에도 같은 값을 반환한다.
`current_route` | string(nullable) | O | 현재 대화 경로. 민원(`complaint`), 질의(`knowledge`), 불확실(`clarify`) 중 하나. <br>제일 처음 새로운 대화가 시작될 때는 `null`로 요청.
`current_complaint_state` | string(nullable) | O | `current_route`가 `complaint`일 때의 현재 민원 상태. <br>- 민원 접수에 필요한 정보 수집(`collecting`).<br>- 민원 중 해결 가이드(`guiding`).<br>- 민원 중 불확실(`clarifying`). 그 외 경로에서는 모두 `null`.
`message.message_id` | string | O | 이번 메시지의 ID. 같은 `conversation_id` 안에서 고유하며, 대화 중복 처리 방지에 사용.
`message.text` | string(nullable) | O | 이번 메시지에서 입력된 텍스트. 사진만 왔다면 `null` 가능.
`message.images` | array<object> | O | 이번 메시지에 새로 첨부한 이미지 목록. 없으면 `[]`.
`message.images[].attachmentId` | integer(Long) | O | 백엔드가 부여한 파일 고유 ID.
`message.images[].url` | string | O | 백엔드가 전달한 이미지 접근 URL. AI가 VLM 분석에 사용한다.
`conversation_history` | array<object> | O | 이전 대화 목록. 오래된 메시지부터 정렬하며, 현재 `message`는 포함하지 않는다. 없으면 `[]`.
`conversation_history[].message_id` | string | O | 이전 메시지의 ID.
`conversation_history[].role` | string | O | 메시지 작성자. 사용자(`user`) 또는 AI(`assistant`).
`conversation_history[].text` | string(nullable) | O | 이전 메시지의 텍스트. 이미지로만 구성되었다면 `null` 가능.
`conversation_history[].images` | array<object> | X | 과거 user 메시지에 첨부된 이미지와 분석 맥락. assistant 메시지에는 사용하지 않는다.
`conversation_history[].images[].attachmentId` | integer(Long) | O | 백엔드가 부여한 파일 고유 ID.
`conversation_history[].images[].summary` | string(nullable) | O | 이미지 분석 요약. 없으면 `null`.
`conversation_history[].images[].ocrText` | string(nullable) | O | 이미지에서 읽은 텍스트. 없으면 `null`.
`complaint_draft` | object(nullable) | O | 현재까지 누적된 민원 초안. 새로운 대화이거나 민원 초안이 없으면 `null`.
`complaint_draft.issue_type` | string | X | [허용된 민원 유형](https://github.com/100-hours-a-week/KTB4-19th-wiki/wiki/%5BAI%5D-%EB%AA%A8%EB%8D%B8-API-%EC%84%A4%EA%B3%84/_edit#v1-%EB%AF%BC%EC%9B%90-%ED%83%9D%EC%86%8C%EB%85%B8%EB%AF%B8-%EB%B3%B4%EA%B8%B0) 중 하나. 분류가 어려우면 `other`.
`complaint_draft.location` | string(nullable) | X | 현재까지 파악된 발생 위치. 모르면 `null`.
`complaint_draft.symptom` | string(nullable) | X | 현재까지 파악된 불편 증상. 모르면 `null`.
`complaint_draft.occurred_at` | string(nullable) | X | 불편이 발생하거나 발견된 시각. ISO 8601 형식으로 전달하며, 모르면 `null`.
`complaint_draft.attachmentIds` | array<integer(Long)> | X | 현재 민원 초안에 연결된 이미지 ID 목록. 같은 민원 턴이 병합될 때 새 ID를 누적하고, 중복 ID는 한 번만 둔다.

> `current_route`가 `complaint`가 아니면 `current_complaint_state`는 `null`이다. `current_route`가 `null`이면 `current_complaint_state`도 `null`이다.

> `message.text`가 `null`이거나 빈 문자열이면 `message.images`에는 최소 1개의 이미지가 있어야 한다. 반대로 `message.images`가 비어 있으면 `message.text`에는 빈 문자열이 아닌 텍스트가 있어야 한다.

> `message.images[].url`은 백엔드가 접근 권한과 형식을 검증한 URL이어야 한다. 이미지 식별은 URL이 아닌 `attachmentId`를 사용한다. `occurred_at`의 기준 시간대는 `Asia/Seoul`로 한다.

#### 2) 성공 응답 예시 — `200 OK`

```json
{
  "code": "ai_response_success",
  "turn_id": "35a907db-8699-428e-b95b-387feac515a4",
  "trace_id": "e2dc059c-ddd9-4886-bf16-56504a9a38d2",
  "data": {
    "route": "complaint",
    "complaint_intent": "register",
    "next_complaint_state": null,
    "reply": "A동 3층 욕실의 누수 문제로 민원을 접수할까요?",
    "result": {
      "complaint_draft": {
        "issue_type": "leak",
        "location": "A동 3층 욕실",
        "symptom": "세탁기 밑으로 물이 샘",
        "attachmentIds": [123],
        "representative_attachment_id": 123,
        "urgency_score": 80,
        "is_urgent": true,
        "urgency_version": "urgency-llm-v1-phase0"
      },
      "qa_card_draft": null,
      "missing_fields": [],
      "citations": [],
      "has_sufficient_evidence": null,
      "image_analysis": null
    },
    "meta": {
      "model": "gpt-5-nano",
      "timing_ms": 842
    }
  }
}
```

| 필드 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| `code` | string | O | 응답 결과 코드. 성공 시 `ai_response_success`, 실패 시 `ai_response_error`. <br> 실패는 [2-5 참고](https://github.com/100-hours-a-week/KTB4-19th-wiki/wiki/%5BAI%5D-%EB%AA%A8%EB%8D%B8-API-%EC%84%A4%EA%B3%84/_edit#2-5-%EC%9D%91%EB%8B%B5-%EC%83%81%ED%83%9C-%EC%BD%94%EB%93%9C-%EB%B0%8F-%EC%98%A4%EB%A5%98-%EC%B2%98%EB%A6%AC). |
| `turn_id` | string | O | 요청의 `turn_id`와 같은 AI 턴 ID. |
| `trace_id` | string | O | 요청의 `trace_id`와 같은 로그 추적 ID. |
| `data` | object | O | AI가 처리한 대화 결과. |
| `data.route` | string | O | AI가 처리한 대화 종류: 민원(`complaint`), 질의(`knowledge`), 불확실(`clarify`). |
| `data.complaint_intent` | string(nullable) | O | 민원 경로에서 파악한 사용자 목적: 해결 가이드(`guide`), 민원 접수(`register`), 가이드인지 접수인지 불확실(`unknown`). 민원 경로가 아니면 `null`. |
| `data.next_complaint_state` | string(nullable) | O | 다음 민원 상태. `collecting`, `guiding`, `clarifying` 중 하나이며, 질의·불확실 경로 또는 AI 처리가 끝난 경우 `null`. |
| `data.reply` | string | O | 화면에 보여줄 AI 답변. |
| `data.result` | object | O | 경로별 결과. <br>민원은 `complaint_draft`, `missing_fields`, `image_analysis`를 사용하고 해결 가이드에 근거가 있으면 `citations`를 함께 사용한다. 질의는 `citations`, `has_sufficient_evidence`를 사용하며, 질의 근거가 부족하면 `qa_card_draft`를 함께 반환한다. |
| `data.result.complaint_draft` | object(nullable) | O | 민원 경로에서 이번 응답으로 갱신한 민원 초안. `attachmentIds`는 현재 민원에 연결된 누적 ID 목록이며, 변경 사항이 없거나 민원 경로가 아니면 `null`. |
| `data.result.complaint_draft.representative_attachment_id` | integer(Long)(nullable) | X | 민원 필수 항목이 모두 충족되어 `missing_fields`가 빈 배열인 응답에서 제공하는 대표 이미지 첨부 ID. 연결된 이미지가 없으면 `null`; 값이 있으면 `attachmentIds`에 포함되어야 한다. 요청에는 포함하지 않는다. |
| `data.result.complaint_draft.urgency_score` | integer(nullable) | X | 접수 시점 사실 기반 상대적 검토 우선도 지수(0~100). 위해 발생 확률이나 법정 대응시간이 아니며, 자동 출동·SLA·접수 거절에 사용하지 않는다. 민원 필수 항목이 모두 충족된 응답에서만 채워지고, 근거 추출에 실패하면 `null`(미채점 — `false`로 대체하지 않는다). 요청에는 포함하지 않는다. |
| `data.result.complaint_draft.is_urgent` | boolean(nullable) | X | `urgency_score` 기반 긴급 여부 판정. `urgency_score`가 `null`이면 함께 `null`. 요청에는 포함하지 않는다. |
| `data.result.complaint_draft.urgency_version` | string(nullable) | X | 긴급도 산정에 쓰인 근거 추출 모델/프롬프트·점수 공식·임계값 조합의 버전. 공식이 바뀌면 값이 바뀌므로 버전이 다른 점수는 그대로 비교하지 않는다. `urgency_score`가 `null`이어도 값이 채워질 수 있다. 요청에는 포함하지 않는다. |
| `data.result.qa_card_draft` | object(nullable) | O | 질의 근거가 부족할 때 관리자에게 전달할 QA 카드 초안. 그 외에는 `null`. |
| `data.result.qa_card_draft.question` | string | X | 관리자에게 전달할 사용자 질문 원문. |
| `data.result.missing_fields` | array<string> | O | 아직 부족한 민원 필드 목록. 허용값은 `location`, `symptom`. 없으면 `[]`. |
| `data.result.citations` | array<object> | O | 답변에 사용한 근거 목록. 없으면 `[]`. |
| `data.result.citations[].source_type` | string | O | 근거 출처. 건물 문서(`building_document`), QA 해결 이력(`qa_history`), 웹 검색(`web`) 중 하나. |
| `data.result.citations[].source_id` | string(nullable) | O | 내부 문서 또는 QA 해결 이력의 ID. 웹 검색 결과이면 `null`. |
| `data.result.citations[].title` | string | O | 근거 제목. |
| `data.result.citations[].snippet` | string(nullable) | O | 답변의 근거가 된 내용 일부. 없으면 `null`. |
| `data.result.citations[].url` | string(nullable) | O | 웹 검색 결과의 원문 URL. 내부 문서 또는 QA 해결 이력이면 `null`. |
| `data.result.has_sufficient_evidence` | boolean(nullable) | O | 질의 근거 충분 여부. 민원 경로에서는 `null`. |
| `data.result.image_analysis` | object(nullable) | O | 이번 요청 이미지 분석 결과. 이미지가 없으면 `null`. route가 `complaint`, `knowledge`, `clarify` 중 어느 것이든 반환할 수 있다. |
| `data.result.image_analysis.images` | array<object> | O | 첨부 이미지별 분석 결과. 입력 순서와 동일하다. |
| `data.result.image_analysis.images[].attachmentId` | integer(Long) | O | 분석 대상 파일의 백엔드 고유 ID. |
| `data.result.image_analysis.images[].summary` | string(nullable) | O | 이미지에서 관찰한 내용을 요약한다. 보이는 사실만 기술한다. |
| `data.result.image_analysis.images[].ocrText` | string(nullable) | O | 이미지에서 읽은 텍스트. 판독할 수 없으면 `null`. |
| `data.meta` | object | O | 모델명과 처리 시간 같은 운영용 정보. |
| `data.meta.model` | string | O | 응답 생성에 사용한 모델명. |
| `data.meta.timing_ms` | integer | O | AI 서버가 요청을 처리하는 데 걸린 전체 시간(ms). |

> `data.result.complaint_draft`는 요청의 `complaint_draft`에 이번 턴에서 추출한 값을 병합한 누적 민원 초안이다. 이번 턴에 값이 추출되지 않은 필드는 기존 값을 유지한다. `attachmentIds`는 해당 민원에 연결된 이미지 ID를 누적하며, 요청에는 `representative_attachment_id`를 포함하지 않는다. 응답에서 `missing_fields`가 빈 배열이면 대표 이미지 선택 로직이 `attachmentIds` 중 하나를 지정한다. 이미지 분석 상세는 초안에 복사하지 않고 user 메시지 history에 둔다. 기존 값을 비우는 동작은 V1 범위에서 지원하지 않는다.

> 긴급도 3필드(`urgency_score`, `is_urgent`, `urgency_version`)는 현재 **Phase 0(shadow 평가) 단계**다. AI는 값을 계산해 항상 응답에 포함하지만, `[긴급]` 같은 공식 화면 표시나 인사이트 집계로 쓰려면 담당자 라벨 기준·임계값·누락률·null 처리 UI가 먼저 확정돼야 한다. `is_urgent`는 `urgency_score`에서 파생된 값이므로 임계값 재구현 없이 그대로 사용하고, `urgency_score`는 검증·디버깅용 보조 수치로만 노출을 권장한다. 공식·임계값이 바뀌면 `urgency_version`도 함께 바뀌므로, 버전이 다른 값은 그대로 비교하거나 합산하지 않는다.

Intent는 입력과 관계없이 VLM으로 route를 분류한다. 이미지가 있으면 같은 호출에서 이미지별 `summary`, `ocrText`도 분석한다. 텍스트·이미지·대화 맥락으로 의도를 판단하며, 이미지 단독이고 사진을 요청한 맥락도 없으면 `clarify`로 보낸다. 이미지 요약만으로 질문이나 민원 의도를 추정하지 않는다. `image_analysis`는 이번 요청에서 새로 첨부된 이미지의 분석 결과다. BE는 결과를 해당 user 메시지의 history `images`에 저장하며, assistant history에는 `images`를 보내지 않는다. `complaint_draft.attachmentIds`에는 현재 민원에 연결된 ID를 누적하고, 이미지 요약과 OCR은 history에서 제공한다.

AI는 민원 접수·상태 변경·알림 발송을 실행하지 않는다. 사용자가 접수를 확정하면 백엔드가 민원을 저장하고 진행 중인 대화 상태를 종료한다.

> 민원 초안이 완성되면 백엔드는 AI 응답을 바탕으로 확인 카드를 표시한다. 입주민의 접수 확인 결과는 AI API에 전달하지 않으며, 백엔드가 직접 민원을 저장하고 대화를 종료한다.

> 질의는 응답에서 `next_complaint_state`가 `null`이다. 충분한 근거를 찾지 못하면(`has_sufficient_evidence: false`) AI는 답변 불가 안내를 `reply`에 담고, 같은 응답의 `qa_card_draft`에 관리자에게 전달할 질문을 반환한다. 백엔드는 이 초안을 QA 카드로 저장해 관리자에게 전달하고, 관리자 답변이 완료된 카드는 색인 파이프라인을 거쳐 검색 지식으로 추가한다.

#### 3) 질의 근거 부족 응답 예시 — `200 OK`

```json
{
  "code": "ai_response_success",
  "turn_id": "35a907db-8699-428e-b95b-387feac515a4",
  "trace_id": "e2dc059c-ddd9-4886-bf16-56504a9a38d2",
  "data": {
    "route": "knowledge",
    "complaint_intent": null,
    "next_complaint_state": null,
    "reply": "건물 문서에서 근거를 찾지 못해 답변드리기 어렵습니다. 질문을 관리자에게 전달해 두었습니다.",
    "result": {
      "complaint_draft": null,
      "qa_card_draft": {
        "question": "엘리베이터 정기 점검 일정 문의"
      },
      "missing_fields": [],
      "citations": [],
      "has_sufficient_evidence": false,
      "image_analysis": null
    },
    "meta": { "model": "gpt-5-nano", "timing_ms": 512 }
  }
}
```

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


#### 4) 해결 가이드 응답

근거로 사용한 건물 문서·QA 해결 이력은 `citations`에 담고, 웹 검색 결과를 보조로 사용한 경우 해당 항목에 `url`을 추가해 출처를 구분한다. 가이드로 해결되지 않으면 민원 접수 흐름으로 전환하고, 질의 과정에서 파악한 내용은 `complaint_draft`로 이어받는다.


### 2-2. 문서 색인·정리 — `POST /api/v3/ai/indexing/jobs`

백엔드는 어떤 문서가 현재 유효한지 알고 있으므로, 문서 등록·수정·삭제 시 이 API를 호출한다. AI는 S3 원본 조회, OCR·파싱, 개인정보 치환, 정제, 청킹, 임베딩, Qdrant 적재를 수행한다.

같은 엔드포인트를 요청 필드 조합에 따라 세 가지로 사용한다.

| 요청 형태 | 보내는 필드 | 하는 일 | 호출 시점 |
| --- | --- | --- | --- |
| 색인만 | 문서 세 필드 | 문서 한 건을 색인 | 평소 문서 등록·수정 |
| 색인 + 정리 | 문서 세 필드 + `valid_doc_ids` | 문서를 색인한 뒤 유효 목록 밖 문서를 정리 | 한 건물 동기화 배치의 마지막 문서 |
| 정리만 | `valid_doc_ids` | 새 문서 없이 유효 목록 밖 문서만 정리 | 문서 삭제만 발생한 경우 |

문서 세 필드는 `doc_id`, `title`, `file_key`이며, 셋은 함께 보내거나 모두 생략해야 한다. 문서 세 필드와 `valid_doc_ids` 중 적어도 하나는 필요하다.

#### 1) 요청 예시

**색인만**

```json
{
  "building_id": 101,
  "doc_id": "notice-001",
  "title": "물탱크 청소 안내",
  "file_key": "s3://zipsai-files/buildings/101/notice-001.pdf"
}
```

**색인 + 정리**

```json
{
  "building_id": 101,
  "doc_id": "notice-002",
  "title": "승강기 정기 점검 안내",
  "file_key": "s3://zipsai-files/buildings/101/notice-002.pdf",
  "valid_doc_ids": ["rule-2026", "notice-001", "notice-002"]
}
```

**정리만**

```json
{
  "building_id": 101,
  "valid_doc_ids": ["rule-2026", "notice-001"]
}
```

| 필드 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| `building_id` | integer | O | 색인·정리 대상 건물 ID. Qdrant 검색과 삭제 범위를 건물 단위로 격리한다. |
| `doc_id` | string | 묶음 | 문서 교체 단위. 같은 `building_id + doc_id`로 다시 요청하면 해당 문서의 기존 청크를 새 청크로 교체한다. 빈 문자열은 허용하지 않는다. |
| `title` | string | 묶음 | 검색 결과의 출처로 표시할 문서 제목. |
| `file_key` | string | 묶음 | S3 원본 위치. `s3://...`, S3 HTTPS URL, 객체 키를 받을 수 있다. 지원 형식은 PDF와 이미지(JPEG·PNG·TIFF·BMP·WEBP)다. |
| `valid_doc_ids` | array<string> | 선택 | 해당 건물에서 **현재 유효한 문서 전체**의 `doc_id` 목록. 목록에 없는 문서의 Qdrant 청크를 삭제한다. 빈 배열은 허용하지 않는다. |

> `valid_doc_ids`는 이번 배치에서 처리한 문서 목록이 아니라, 해당 건물에서 현재 유효한 문서의 전체 목록이다. 일부 목록을 보내면 목록에 빠진 정상 문서도 삭제될 수 있다.

#### 2) 성공 응답 — `202 Accepted`

```http
HTTP/1.1 202 Accepted
Content-Length: 0
```

`202`는 요청을 접수했다는 의미이며 색인 완료를 뜻하지 않는다. 응답 뒤 배경 작업에서 색인과 정리가 실행된다. V1에서는 작업 결과를 별도 조회하지 않으며, 실패 사유는 컨테이너 로그에 `doc_id`와 함께 기록한다.

#### 3) 요청 검증

| 요청 | 결과 |
| --- | --- |
| 문서 세 필드 중 일부만 전달 | `422 Unprocessable Entity` |
| 문서 세 필드와 `valid_doc_ids`를 모두 생략 | `422 Unprocessable Entity` |
| 빈 `doc_id`, 빈 `file_key`, 빈 `valid_doc_ids` | `422 Unprocessable Entity` |
| 문자열 `building_id` | `422 Unprocessable Entity` |

### 2-3. 인사이트 생성 — `POST /api/v3/ai/insights/generate`

백엔드는 매일 `05:00 KST`에 최근 완료된 7일과 그 직전 7일의 민원을 구성하고, AI가 이를 기반으로 AI 인사이트를 생성한다.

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
  }
}
```

| 필드 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| `building_id` | integer | O | 인사이트를 만들 건물 ID |
| `data_as_of` | string | O | 이번 분석에 포함된 데이터의 마지막 시각 |
| `periods.recent_7d` | object | O | 최근 7일간 접수된 민원 |
| `periods.previous_7d` | object | O | 최근 7일 바로 전의 7일간 민원 |
| `periods.*.from`, `periods.*.to` | string | O | 각 비교 기간의 시작·종료 시각 |
| `periods.*.complaints` | object | O | 해당 기간의 민원 목록. 없으면 `null` |
| `periods.*.complaints.complaint_id` | integer | O | 원본 민원 ID |
| `periods.*.complaints.location` | string | O | 민원 발생 위치 |
| `periods.*.complaints.issue_type` | string | O | 구조화된 민원 유형 |
| `periods.*.complaints.description` | string | O | 민원 내용 또는 증상 |
| `periods.*.complaints.image_observation` | string | O | 사진에서 AI가 확인한 증상이나 오류 표시 |
| `periods.*.complaints.created_at` | string | O | 민원이 접수된 시각 |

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
    }
  ]
}
```

| 필드 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| `insights` | object | O | 관리자에게 보여줄 공통 이슈 후보 목록. 없으면 `[]` |
| `insights.insight_type` | string | O | 인사이트 유형. V1 허용값: `INCREASING_ISSUE` |
| `insights.title` | string | O | 관리자 목록에 표시할 제목 |
| `insights.finding` | string | O | 두 기간을 비교해 관찰한 변화 |
| `insights.why_it_matters` | string | O | 관리자가 해당 변화를 확인해야 하는 이유 |
| `insights.metrics` | object | O | 비교에 사용한 건수 정보. `recent_count`, `previous_count`, `delta_count`, `distinct_unit_count`를 포함 |
| `insights.evidence` | integer | O | 판단 근거가 된 원본 민원 ID 목록 |
| `insights.suggested_follow_up` | string | O | 관리자가 확인할 다음 작업 제안 |

### 2-4. 상태 확인 — `GET /health`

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

### 2-5. 응답 상태 코드 및 오류 처리

`200 OK`는 오류가 없는 성공 응답이므로 각 엔드포인트의 성공 응답 예시에 포함한다. 이 절에서는 오류 응답 상태 코드와 공통 오류 형식을 정의한다.

오류 발생 시 `trace_id`를 포함한 아래 공통 형식으로 응답한다. `/converse`의 응답에는 요청과 같은 `turn_id`도 포함한다. `retry_after_seconds`는 `429` 응답에서만 포함한다.

```json
{
  "message": "ai_response_error",
  "turn_id": "35a907db-8699-428e-b95b-387feac515a4",
  "error": {
    "code": "MODEL_RATE_LIMITED",
    "detail": "모델 호출 한도를 초과했습니다.",
    "retryable": true,
    "retry_after_seconds": 30
  },
  "trace_id": "e2dc059c-ddd9-4886-bf16-56504a9a38d2"
}
```

상태 코드 | 설명 | 오류 코드 | 엔드포인트 | 예시
-- | -- | -- | -- | --
`400` | 요청에 꼭 필요한 값이 없거나 JSON 형식이 깨진 경우 | `MISSING_REQUIRED_FIELD` | `/converse` <br> `/insights/generate` | `/converse`: `building_id`·`turn_id`·`trace_id` 누락, 텍스트와 이미지가 모두 없는 메시지 <br> `/insights/generate`: `building_id`·`trace_id`·`periods`·`data_as_of` 누락
`422` | 요청 형식은 맞지만 필드 조합 또는 값이 계약을 만족하지 않는 경우 | `VALIDATION_ERROR` | `/indexing/jobs` | 문서 세 필드 일부만 전달 <br> 빈 `doc_id`·`file_key`·`valid_doc_ids` <br> 문서와 유효 목록을 모두 생략
`429` | 외부 모델 제공자의 호출 한도를 초과한 경우 | `MODEL_RATE_LIMITED` | `/converse` <br> `/insights/generate` | 입주민 대화가 동시에 몰림 <br> 여러 건물의 인사이트 배치가 한꺼번에 실행됨
`500` | AI Service 내부 코드에서 처리 중 예외가 발생한 경우 | `INTERNAL_SERVER_ERROR` | `/converse` <br> `/insights/generate` | 프롬프트·대화 이력 조립 실패 <br> 모델 응답을 서비스 응답 형식으로 변환하다 오류 발생
`502` | 외부 모델·검색 도구가 잘못된 응답 또는 오류 응답을 보낸 경우 | `MODEL_UPSTREAM_ERROR` | `/converse` <br> `/insights/generate` | 모델이 JSON 대신 일반 문장을 반환 <br> 모델 제공자가 5xx 오류 응답을 반환 <br> 검색 도구가 유효하지 않은 결과를 반환
`503` | 모델 또는 Vector DB가 아직 준비되지 않았거나 사용할 수 없는 경우 | `DEPENDENCY_NOT_READY` | `/converse` <br> `/insights/generate` <br> `/health` | AI 컨테이너 재시작 중모델 API 키·할당량 문제로 호출 불가 <br> Vector DB 연결 전 또는 연결 불가
`504` | 외부 모델 또는 문서 검색 응답이 제한 시간 안에 오지 않은 경우 | `MODEL_TIMEOUT` | `/converse` <br> `/insights/generate` | VLM 이미지 분석이 오래 걸림 <br> LLM 답변 생성 또는 Vector DB 검색 시간이 초과됨 <br> 대량 인사이트 분석이 시간 초과됨

입주민의 빈 메시지는 백엔드의 메시지 전송 API에서 먼저 차단한다. 따라서 AI 서비스의 `400 MISSING_REQUIRED_FIELD`는 주로 백엔드가 AI 요청을 잘못 구성했을 때 발생하는 내부 계약 오류다.

`/insights/generate`가 실패하면 백엔드는 최신 성공 스냅샷을 삭제하지 않는다. 관리자 화면은 기존 `READY` 스냅샷을 유지하고, 실패한 실행은 `FAILED` 상태로 기록한다.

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
    INDEX_API["② POST /api/v3/ai/indexing/jobs<br/>문서 색인·정리 API"]
    INDEXING["Document Indexing<br/>파싱 · 마스킹 · 청킹 · 임베딩 · 적재"]
    INSIGHT_API["③ POST /api/v3/ai/insights/generate<br/>정기 인사이트 API"]
    IA["Insight Analyzer<br/>공통 이슈 후보 생성"]

    CONVERSE --> AGENT
    AGENT --> CI
    AGENT --> KR
    INDEX_API --> INDEXING
    INSIGHT_API --> IA
  end

  subgraph KNOWLEDGE["건물 지식 영역"]
    VDB[("Knowledge VDB<br/>규정 · 공지 · 시설 안내")]
  end

  FE -->|대화 요청| BE
  BE -->|① 동기 호출| CONVERSE
  BE -->|② 비동기 색인·정리 요청| INDEX_API
  KR -->|문서 검색| VDB
  INDEXING -->|문서 청크 적재·정리| VDB
  AGENT -->|답변 · 근거 · 민원 초안| BE
  BE -->|사용자 접수 확인 후 저장| RDB

  SCHED -->|05:00 KST 배치 시작| BE
  RDB -->|최근/이전 7일 · 해결 이력 조회| BE
  BE -->|③ 변화가 있을 때만 호출| INSIGHT_API
  IA -->|후보 · 근거 ID| BE
  BE -->|검증 후 저장| SNAP
  SNAP -->|최신 결과 조회| BE
  BE -->|대화 응답 · 인사이트 표시| FE

  classDef endpoint fill:#FFF3BF,stroke:#F59F00,stroke-width:3px,color:#1F2937;
  classDef backend fill:#E0F2FE,stroke:#0284C7,stroke-width:2px,color:#0F172A;
  classDef module fill:#F3E8FF,stroke:#9333EA,stroke-width:1.5px,color:#2E1065;
  classDef data fill:#DCFCE7,stroke:#16A34A,stroke-width:1.5px,color:#14532D;
  classDef trigger fill:#F1F5F9,stroke:#64748B,stroke-width:1.5px,color:#0F172A;

  class CONVERSE,INDEX_API,INSIGHT_API endpoint;
  class BE backend;
  class AGENT,CI,KR,INDEXING,IA module;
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
  "turn_id": "35a907db-8699-428e-b95b-387feac515a4",
  "trace_id": "e2dc059c-ddd9-4886-bf16-56504a9a38d2",
  "conversation_id": "conv-302-02",
  "building_id": 1,
  "current_route": null,
  "complaint_state": null,
  "resident_context": {
    "unit_id": 57,
    "resident_id": "linda"
  },
  "message": {
    "message_id": "msg-003",
    "text": "분리수거는 언제 해요?",
    "images": []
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
  "turn_id": "35a907db-8699-428e-b95b-387feac515a4",
  "trace_id": "e2dc059c-ddd9-4886-bf16-56504a9a38d2",
  "data": {
    "route": "knowledge",
    "requested_action": null,
    "next_complaint_state": null,
    "reply": "분리수거는 화요일과 금요일 저녁 6시부터 9시까지입니다.",
    "result": {
      "complaint_draft": null,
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
    "meta": { "model": "gpt-5-nano", "timing_ms": 842 }
  }
}
```

### 4-2. 건물 문서 색인·정리

백엔드는 문서마다 한 번씩 요청한다. 새·수정 문서가 여러 건이면 마지막 문서 요청에 `valid_doc_ids`를 함께 보내 정리를 수행한다. 새 문서 없이 삭제만 발생한 경우에는 `valid_doc_ids`만 보낸다.

```http
POST /api/v3/ai/indexing/jobs
Content-Type: application/json
```

```json
{
  "building_id": 101,
  "doc_id": "notice-002",
  "title": "승강기 정기 점검 안내",
  "file_key": "s3://zipsai-files/buildings/101/notice-002.pdf",
  "valid_doc_ids": ["rule-2026", "notice-001", "notice-002"]
}
```

```http
HTTP/1.1 202 Accepted
Content-Length: 0
```

### 4-3. 정기 인사이트 생성

스케줄러는 매일 `05:00 KST`에 배치를 시작한다.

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
| 대화 | `current_route=null`인데 `complaint_state`가 있으면 `422` |
| 대화 | 응답의 `turn_id` 또는 `trace_id`가 요청과 다르면 실패 |
| 인사이트 | 두 분석 기간의 길이가 다르거나 `created_at`이 `data_as_of`보다 미래면 `422` |
| 인사이트 | 두 기간의 민원이 모두 비어 있으면 백엔드는 AI API를 호출하지 않음 |
| 인사이트 | 반환된 `evidence`가 요청의 기간별 `complaint_id` 밖의 ID를 포함하면 검증 실패 |
| 인사이트 | `certainty`가 `REQUIRES_VERIFICATION`이 아니면 검증 실패 |
| 문서 색인 | 문서 세 필드는 모두 전달하거나 모두 생략해야 함 |
| 문서 정리 | `valid_doc_ids`는 해당 건물의 현재 유효 문서 전체 목록이며, 빈 배열이면 실패 |
| 상태 확인 | 모델 또는 Vector DB가 준비되지 않으면 `/health`는 `503` |

> 위 호출·응답은 설계 계약 예시다. 모델명·프롬프트 버전 등 구현 세부값은 관측 정보이며, 요청·응답 필드의 의미를 바꾸지 않는다.
