# 서비스 아키텍처 모듈화

집사이(zipsAI)는 관리 시스템에 익숙하지 않은 **입주민**이 일상어와 사진으로 불편을 설명하면, **관리자**가 민원을 확인·처리하는 주거 관리 서비스다. 입주민은 민원 유형·위치·증상을 처음부터 정확히 적기 어렵고, 관리자는 불완전한 민원을 반복 확인해야 한다. 관리자는 누적 민원을 보고 건물 단위의 공통 이슈도 찾아야 한다.

AI는 입력을 이해하고 필요한 정보를 묻거나 건물 문서에서 근거를 찾는 역할을 한다. 반면 민원 접수·알림·책임 판단은 실제 관리 업무이므로 서비스와 관리자가 맡아야 한다.

AI는 민원을 직접 저장하거나 알림·비용·책임 결정을 실행하지 않는다. AI가 반환한 제안을 검증하고 실제 서비스 상태를 바꾸는 주체는 Service Backend와 관리자다.

### 분리 기준

| 질문 | 집사이 적용 |
| --- | --- |
| 변경 주기가 다른가? | 모델·프롬프트·RAG는 자주 바뀌고, 인증·민원 저장은 안정적으로 유지되어야 한다. |
| 필요한 자원이 다른가? | 사진 분석은 GPU가 필요할 수 있지만, 민원 CRUD는 일반 CPU 서버에서 충분하다. |
| 장애가 서로 전파되면 안 되는가? | AI 또는 외부 모델 API가 실패해도 로그인·민원 조회·관리자 처리는 계속 가능해야 한다. |
| 데이터의 공식 소유자가 다른가? | 민원 상태·알림·승인은 Backend가 소유하고, AI는 분석 결과만 반환한다. |

## 1. 모듈화 적용 후 서비스 아키텍처 다이어그램

```mermaid
flowchart LR
  FE[Frontend] --> BE[Service Backend]
  BE -->|POST /api/v3/ai/converse| AGENT
  subgraph AI[AI Service<br/>초기에는 하나의 배포 단위]
    AGENT[AI Agent<br/>route · workflow · response]
    CI[Complaint Intelligence<br/>내부 코드 모듈]
    KR[Knowledge Retrieval<br/>내부 코드 모듈]
    IA[Insight Analyzer<br/>내부 코드 모듈]
    AGENT -->|함수 호출| CI
    AGENT -->|함수 호출| KR
  end
  KR --> VDB[(Knowledge VDB)]
  BE <--> RDB[(Service RDB)]
  SCH[Scheduler<br/>매일 12:00 KST] --> BE
  BE -->|POST /api/v3/ai/insights/generate| IA
  IA -->|후보 반환| BE
```

### 요청 흐름

1. Frontend는 모든 요청을 Service Backend로 보낸다.
2. Backend는 인증과 권한을 확인하고, 대화 상태·기존 민원 초안을 포함해 AI Service를 호출한다.
3. AI Service의 Agent 모듈은 의도를 `complaint`, `knowledge`, `clarify`로 분기한다. 민원은 Complaint Intelligence, 지식 질의는 Knowledge Retrieval에 함수 호출로 위임한다.
4. AI는 답변·민원 초안 변경분·근거만 반환한다. 실제 민원 저장, 관리자 알림, 상태 변경은 Backend가 사용자 확인 뒤 실행한다.
5. 매일 12:00 KST에는 Scheduler가 Backend의 인사이트 배치를 시작한다. Backend가 기간별 민원과 해결 이력으로 근거 묶음을 만들고 AI Service의 Insight Analyzer가 공통 이슈 **후보**를 반환한다. Backend가 근거를 검증한 뒤 Snapshot으로 저장한다.

## 2. 모듈 책임과 분리 이유

| 모듈 | 담당 기능 | 분리 이유 |
| --- | --- | --- |
| Service Backend | 인증, 민원 저장·조회, 알림, 관리자 승인 | 서비스의 공식 데이터와 상태 변경을 한 곳에서 관리한다. |
| AI Service | 대화 흐름 결정, AI 모듈 조합, 응답 형식 통일 | 모델·프롬프트 변경을 Backend와 분리한다. |
| Complaint Intelligence | 텍스트·이미지에서 민원 유형·위치·위험 신호 추출 | VLM/LLM 모델을 교체해도 다른 서비스 기능에 영향을 주지 않게 한다. |
| Knowledge Retrieval | 건물 공지·규정·매뉴얼 검색과 근거 반환 | 답변 근거를 분리해 관리하고, 근거가 부족하면 추측하지 않게 한다. |
| Insight Analyzer | 기간별 민원에서 공통 이슈 후보 생성 | 일일 분석이 실시간 대화 흐름과 섞이지 않게 한다. |


### AI Service 내부의 처리 경계

```mermaid
flowchart LR
  IN[대화 입력] --> R{Intent Router}
  R -->|민원| U[Complaint Understanding]
  R -->|건물 지식 질의| Q[RAG QA]
  R -->|의도 불명확| C[Clarify]
  U --> T[Triage]
  T --> D{Next action}
  D -->|안내| G[Guide response]
  D -->|정보 부족| A[Ask follow-up]
  D -->|관리 필요| E[Escalation proposal]
  Q --> G
```

민원 흐름은 `Understand → Triage → Retrieve → Decide → Act`로 제한한다. AI의 `Act`는 “접수 제안·추가 질문·관리자 이관 제안”까지이며, 실제 접수·알림·비용 또는 책임 확정은 Backend와 관리자의 권한이다.

## 3. 모듈 간 인터페이스 설계

Backend와 AI Service는 내부 REST/JSON API로 통신한다. Frontend는 AI Service를 직접 호출하지 않는다.

- **REST/JSON**: Backend와 AI Service가 별도 배포 단위이므로, 서로의 내부 코드가 아니라 요청·응답 계약으로 연결한다.
- **실시간 대화는 동기 호출**: 입주민은 답변이나 다음 질문을 바로 확인해야 한다.
- **인사이트는 정기 호출**: 관리자용 기능이므로 매일 정해진 시각에 실행해 대화 응답과 경쟁하지 않게 한다.

| API | 호출 주체 | 역할 | AI의 부수효과 |
| --- | --- | --- | --- |
| `POST /api/v3/ai/converse` | Service Backend | 실시간 대화·민원 분석 | 없음 |
| `POST /api/v3/ai/insights/generate` | 인사이트 배치 Backend | 일일 공통 이슈 후보 생성 | 없음 |

`/converse`의 핵심 입출력은 다음과 같다.

```json
{
  "trace_id": "tr-001",
  "building_id": 1,
  "message": { "text": "욕실에 물이 새요", "image_urls": [] },
  "complaint_draft": null
}
```

```json
{
  "route": "complaint",
  "reply": "욕실 누수 민원으로 접수할까요?",
  "draft_patch": { "issue_type": "water_leak", "location": "bathroom" },
  "missing_fields": [],
  "citations": []
}
```

AI Service는 Service RDB를 직접 수정하지 않는다. API 응답은 버전을 명시하고, 기존 필드는 삭제·의미 변경하지 않는 방식으로 호환성을 유지한다.

`building_id`는 건물별 문서만 검색하게 하고, `complaint_draft`는 이미 받은 정보를 다시 묻지 않기 위해 전달한다. `trace_id`는 문제가 생겼을 때 Backend와 AI Service의 같은 요청을 찾기 위해 사용한다.


## 4. 모듈화로 기대되는 효과와 장점

| 관점 | 기대 효과 |
| --- | --- |
| 개발 | Backend와 AI 팀이 API 계약을 기준으로 병렬 작업할 수 있다. 모델·프롬프트 변경도 AI 영역에서 처리한다. |
| 배포 | AI Service만 따로 배포할 수 있어, 모델 변경이 민원·인증 기능의 배포로 이어지지 않는다. |
| 안정성 | AI는 분석 결과만 반환하고, Backend가 민원 저장·알림·승인을 맡는다. AI 오류가 서비스 상태 변경으로 바로 이어지지 않는다. |
| 운영 | AI 장애가 발생해도 로그인·기존 민원 조회·관리자 기능은 유지된다. 필요하면 사진 분석처럼 부하가 큰 기능만 분리할 수 있다. |

## 5. 서비스 시나리오 적합성 근거

### 시나리오 1. 민원 이미지 분석 모델을 교체하는 경우

예를 들어 더 정확한 VLM으로 교체하거나 `issue_type` 분류 프롬프트를 개선해야 할 수 있다. 이 변경은 Complaint Intelligence 내부에서 수행하고, 기존 `ComplaintUnderstandingResult v1` 계약을 지킨다. 따라서 Frontend, 민원 저장 로직, Agent의 다음 행동 분기는 변경하지 않아도 된다. 모델 변경의 영향 범위가 **모델 모듈과 계약 검증**으로 제한된다.

### 시나리오 2. AI Service 또는 외부 모델 API가 실패하는 경우

AI Service가 시간 초과되거나 외부 모델 API를 호출하지 못해도, Backend가 소유한 로그인·기존 민원 조회·관리자 화면은 정상 동작한다. 진행 중인 대화에는 민원 등록 화면 또는 관리자 문의 경로를 제공하며, AI 실패가 이미 저장된 민원 데이터의 손실이나 상태 변경으로 이어지지 않는다. AI 장애의 영향은 AI 보조 기능으로 제한된다.

### 시나리오 3. 문서가 부족한 건물에서 RAG 답변 근거가 없는 경우

고시원처럼 관리 규정·매뉴얼이 충분하지 않은 건물은 RAG가 바로 정확한 답을 내기 어렵다. Knowledge Retrieval이 근거 부족을 반환하면 Agent는 추측하지 않고 추가 정보 요청 또는 민원 전환을 제안한다. 이후 문서가 쌓이면 Retrieval 인덱스만 보강하면 되며, 민원·대화 도메인 코드를 수정할 필요가 없다.

### 시나리오 4. 관리자 인사이트 기능을 개선하는 경우

인사이트는 매일 12:00 KST의 배치로 실행되며, 실시간 대화 경로와 분리된다. 분석 주기, 비교 기간, 프롬프트 또는 분석 모델을 바꿔도 Insight Analyzer와 배치 입력 계약만 조정하면 된다. 채팅 응답 지연이나 실시간 민원 접수에 영향을 주지 않는다.

### 시나리오 5. 책임·비용 판단이 필요한 민원

AI는 위험도와 근거를 바탕으로 자가조치·추가 질문·관리자 이관을 제안할 수 있다. 그러나 비용 부담, 과실, 수리 승인처럼 서비스상 중요한 결정은 Backend의 권한 흐름과 관리자의 승인으로만 확정한다. 이 경계는 AI를 보조 도구로 사용하면서도 주거 관리 도메인의 책임 소재를 안전하게 유지한다.
