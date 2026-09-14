# 표준화된 도구 통합 및 외부 API 활용 설계

## 1. 외부 시스템 상호작용 시나리오

| 서비스 기능 | 시스템과의 상호작용 | 도구·서비스 | 역할 | 호출 목적 |
| --- | --- | --- | --- | --- |
| 문서 업로드 | 업로드된 문서 파일의 파싱 요청 | `Docling` | PDF 문서를 구조화된 텍스트와 문서 정보로 변환 | 검색 가능한 문서 데이터 생성 |
| 문서 인덱싱 및 사용자 질의 | 문서 청크와 사용자 질문의 임베딩 생성 요청 | `BGE-M3` | 문서 청크와 질문을 벡터로 변환 | 문서 벡터 저장 및 사용자 질문과 관련된 문서 검색 |
| Agent 의도 분기 및 답변 생성 | 사용자 요청과 검색된 근거를 LLM에 전달 | `GPT-5-nano` | 사용자 의도 분석, Agent 실행 흐름 분기, 근거 기반 답변·민원 요약·관리자 인사이트 생성 | 요청에 적합한 기능을 실행하고 근거 기반 응답 제공 |
| V1 민원 이미지 분석 | 민원 이미지를 VLM API에 전달 | `GLM-5.3-Flash` | 민원 이미지의 내용 분석 및 이미지 기반 민원 요약 | 사용자가 입력한 민원 내용을 보완하고 민원 카드 생성에 활용 |
| V2 민원 이미지 분석 | 민원 이미지를 자체 서빙 VLM에 전달 | `Qwen3-VL-8B` | GLM-5.3-Flash의 이미지 분석 역할을 자체 모델로 대체 | 외부 API 의존도와 비용을 줄이고 민원 이미지를 내부에서 처리 |
| 민원 해결 가이드 생성 | 해결 가이드 요청을 웹 검색 서비스에 전달 | `SearXNG` | 관련 웹 검색 결과와 출처 후보 수집 | 건물 문서와 QA 해결 이력에 외부 검색 결과를 보완하여 근거 기반 해결 가이드 생성 |


## 2. MCP 도입 여부 및 통합 방식

### 2.1 MCP 도입 여부

본 서비스의 도구 호출 흐름은 문서 파싱, 임베딩, 답변 생성, 이미지 분석, 웹 검색으로 정해져 있다. AI Agent가 실행 중 새로운 도구를 탐색하거나 임의로 선택하는 구조가 아니라, 사용자 요청을 분류한 뒤 사전에 정의된 흐름에 따라 필요한 도구를 호출한다. 따라서 현재 범위에서는 MCP를 도입하지 않고 내부 인터페이스와 REST API를 사용한다. MCP 서버와 클라이언트를 추가로 운영하는 것보다 현재 기능을 단순하게 구현하고 관리할 수 있다고 판단했다.

### 2.2 REST 기반 통합 구조

| 구분 | 설계 내용 |
| --- | --- |
| 호출 방식 | 내부 라이브러리 인터페이스 또는 REST API |
| 호출 대상 | Docling, BGE-M3, GPT-5-nano API, GLM-5.3-Flash API, SearXNG, Qwen3-VL-8B |
| 인증 관리 | API 키를 AI 서버의 환경 변수로 관리하고 클라이언트와 로그에 노출하지 않음 |
| 공통 처리 | 요청 검증, 타임아웃, 재시도, 속도 제한, 오류 기록, 캐시 처리 |
| 응답 처리 | 도구별 응답을 AI 서비스에서 사용하는 형식으로 변환 |


### 2.3  확장 방식

새로운 도구나 API가 추가되면 해당 호출 로직을 AI 서비스에 별도로 추가한다.   
호출 로직은 기존 기능과 분리하고 요청·응답 형식은 일정하게 유지해 기존 서비스의 수정 범위를 최소화한다.

## 3. 전체 통합 다이어그램

```mermaid
flowchart TB
    %% ① 건물 지식 준비
    subgraph PREP["① 건물 지식 준비"]
        DOCS["건물 관련 문서"]
        PARSE["Docling<br/>문서 파싱"]
        PREPROCESS["전처리"]
        MASK["민감정보 마스킹"]
        CHUNK["청킹"]
        EMBED["BGE-M3<br/>문서 임베딩"]
        VDB[("Qdrant<br/>문서 DB")]

        DOCS --> PARSE
        PARSE --> PREPROCESS
        PREPROCESS --> MASK
        MASK --> CHUNK
        CHUNK --> EMBED
        EMBED --> VDB
    end

    %% ② 입주민 대화 처리
    subgraph CONVERSATION["② 입주민 대화 처리"]
        RESIDENT["입주민"]
        FRONT["입주민 서비스"]
        BE_REQUEST["백엔드<br/>대화 요청 전달"]
        AGENT["AI Agent<br/>요청 분석"]
        ROUTE{"처리 경로 분기"}

        RESIDENT --> FRONT
        FRONT --> BE_REQUEST
        BE_REQUEST --> AGENT
        AGENT --> ROUTE

        %% A. 건물 질의
        subgraph QUESTION["A. 건물 질의"]
            Q_START["질의 분석"]
            Q_EMB["BGE-M3<br/>질의 임베딩"]
            Q_SEARCH["관련 문서 검색"]
            Q_ANSWER["LLM<br/>근거 기반 답변 생성"]

            Q_START --> Q_EMB
            Q_EMB --> Q_SEARCH
            Q_SEARCH --> VDB
            VDB --> Q_ANSWER
        end

        %% B. 민원
        subgraph COMPLAINT["B. 민원"]
            C_START["민원 경로 진입"]
            ACTION{"입주민 요청"}

            C_START --> ACTION

            %% B-1. 민원 접수
            subgraph REGISTER["B-1. 민원 접수"]
                TEXT_ANALYSIS["LLM<br/>민원 텍스트 분석·요약"]
                HAS_IMAGE{"사진 포함?"}
                IMAGE_ANALYSIS["VLM<br/>민원 이미지 분석"]
                CARD["민원 카드 생성"]
                DRAFT_CHECK["백엔드<br/>민원 카드 검증"]
                REVIEW["입주민 확인 화면"]
                CONFIRM{"최종 확인?"}
                SAVE["백엔드<br/>민원 저장"]
                REVISE["수정 요청 반영"]

                TEXT_ANALYSIS --> HAS_IMAGE
                HAS_IMAGE -->|"예"| IMAGE_ANALYSIS
                IMAGE_ANALYSIS --> CARD
                HAS_IMAGE -->|"아니요"| CARD
                CARD --> DRAFT_CHECK
                DRAFT_CHECK --> REVIEW
                REVIEW --> CONFIRM
                CONFIRM -->|"확인"| SAVE
                CONFIRM -->|"수정"| REVISE
                REVISE --> CARD
            end

            %% B-2. 해결 가이드
            subgraph GUIDE["B-2. 해결 가이드"]
                G_QUERY["가이드 요청 분석"]
                G_EMB["BGE-M3<br/>질의 임베딩"]
                G_DOC["건물 문서 검색"]
                G_COMPLAINT["QA 해결 이력 검색"]
                WEB["SearXNG<br/>외부 정보 검색"]
                G_EVIDENCE["검색 근거 통합"]
                G_ANSWER["LLM<br/>근거 기반 해결 가이드 생성"]

                G_QUERY --> G_EMB
                G_EMB --> G_DOC
                G_EMB --> G_COMPLAINT
                G_QUERY --> WEB
                G_DOC --> G_EVIDENCE
                G_COMPLAINT --> G_EVIDENCE
                WEB --> G_EVIDENCE
                G_EVIDENCE --> G_ANSWER
            end

            C_CLARIFY["추가 질문으로<br/>민원 요청 명확화"]

            ACTION -->|"민원 접수"| TEXT_ANALYSIS
            ACTION -->|"해결 가이드"| G_QUERY
            ACTION -->|"불명확"| C_CLARIFY
        end

        RDB[("민원 DB<br/>민원·사진 분석·처리 이력")]

        ROUTE -->|"질의"| Q_START
        ROUTE -->|"민원"| C_START
        ROUTE -->|"불명확"| CLARIFY["추가 질문으로<br/>대화 의도 확인"]

        Q_SEARCH --> VDB
        G_DOC --> VDB
        G_COMPLAINT --> RDB
        SAVE --> RDB

        BE_RESPONSE["백엔드<br/>응답 전달"]
        RESULT_VIEW["입주민 서비스<br/>결과 표시"]

        Q_ANSWER --> BE_RESPONSE
        G_ANSWER --> BE_RESPONSE
        SAVE --> BE_RESPONSE
        C_CLARIFY --> BE_RESPONSE
        CLARIFY --> BE_RESPONSE
        BE_RESPONSE --> RESULT_VIEW
    end

    %% ③ 관리자 정기 인사이트
    subgraph INSIGHT["③ 관리자 정기 인사이트"]
        SCHEDULER["스케줄러<br/>정기 실행"]
        RANGE["백엔드<br/>인사이트 유형별 민원 날짜 범위 설정"]
        DB_REQUEST["백엔드 → 민원 DB<br/>대상 민원 요청"]
        AGGREGATE["민원 후보 집계"]
        ANALYZER["LLM<br/>관리자 인사이트 생성"]
        SNAPSHOT[("인사이트 스냅샷")]
        ADMIN["관리자 대시보드"]

        SCHEDULER --> RANGE
        RANGE --> DB_REQUEST
        DB_REQUEST --> RDB
        RDB --> AGGREGATE
        AGGREGATE --> ANALYZER
        ANALYZER --> SNAPSHOT
        SNAPSHOT --> ADMIN
    end

    MODEL_NOTE["모델 운영 계획<br/>V1: GPT-5 nano · GLM-5.3-Flash<br/>V2: Qwen3-VL-8B"]
    MODEL_NOTE -. 적용 .-> AGENT
    MODEL_NOTE -. 텍스트 분석 .-> TEXT_ANALYSIS
    MODEL_NOTE -. 이미지 분석 .-> IMAGE_ANALYSIS
    MODEL_NOTE -. 답변·가이드 생성 .-> Q_ANSWER
    MODEL_NOTE -. 인사이트 생성 .-> ANALYZER

    %% 구역별 배경색
    style PREP fill:#EFF6FF,stroke:#3B82F6,stroke-width:2px,color:#1E3A5F
    style CONVERSATION fill:#FAFAFA,stroke:#94A3B8,stroke-width:2px,color:#334155
    style QUESTION fill:#F5F3FF,stroke:#8B5CF6,stroke-width:2px,color:#4C1D95
    style COMPLAINT fill:#FFF7ED,stroke:#F97316,stroke-width:2px,color:#7C2D12
    style REGISTER fill:#FFF1F2,stroke:#FB7185,stroke-width:1.5px,color:#881337
    style GUIDE fill:#FFFBEB,stroke:#F59E0B,stroke-width:1.5px,color:#78350F
    style INSIGHT fill:#ECFDF5,stroke:#10B981,stroke-width:2px,color:#064E3B

    %% 노드 유형별 색상
    classDef actor fill:#FFFFFF,stroke:#64748B,stroke-width:1.5px,color:#1E293B
    classDef backend fill:#DBEAFE,stroke:#2563EB,stroke-width:1.5px,color:#1E3A8A
    classDef process fill:#F1F5F9,stroke:#64748B,stroke-width:1.5px,color:#334155
    classDef decision fill:#FFFFFF,stroke:#475569,stroke-width:2px,color:#1E293B
    classDef data fill:#FCE7F3,stroke:#DB2777,stroke-width:1.5px,color:#831843

    %% AI 모델 및 외부 도구 색상
    classDef llm fill:#DCFCE7,stroke:#16A34A,stroke-width:2px,color:#14532D
    classDef vlm fill:#FEF3C7,stroke:#D97706,stroke-width:2px,color:#78350F
    classDef embedding fill:#EDE9FE,stroke:#7C3AED,stroke-width:2px,color:#4C1D95
    classDef search fill:#CFFAFE,stroke:#0891B2,stroke-width:1.5px,color:#164E63
    classDef parser fill:#E0F2FE,stroke:#0284C7,stroke-width:1.5px,color:#0C4A6E
    classDef note fill:#ECEFF1,stroke:#607D8B,stroke-width:1.5px,color:#263238

    %% 사용자·화면
    class RESIDENT,FRONT,REVIEW,RESULT_VIEW,ADMIN actor

    %% 백엔드
    class BE_REQUEST,DRAFT_CHECK,SAVE,BE_RESPONSE,RANGE,DB_REQUEST,AGGREGATE backend

    %% LLM 사용
    class AGENT,Q_START,Q_ANSWER,TEXT_ANALYSIS,CARD,REVISE,G_QUERY,G_ANSWER,C_CLARIFY,CLARIFY,ANALYZER llm

    %% VLM 사용
    class IMAGE_ANALYSIS vlm

    %% 임베딩 모델
    class EMBED,Q_EMB,G_EMB embedding

    %% 검색 도구
    class Q_SEARCH,G_DOC,G_COMPLAINT,WEB search

    %% 문서 파싱
    class PARSE parser

    %% 일반 처리
    class PREPROCESS,MASK,CHUNK,C_START,G_EVIDENCE,SCHEDULER process

    %% 데이터 저장소
    class DOCS,VDB,RDB,SNAPSHOT data

    %% 분기
    class ROUTE,ACTION,HAS_IMAGE,CONFIRM decision

    %% 모델 운영 계획
    class MODEL_NOTE note
```

> 초록색은 LLM, 노란색은 VLM, 보라색은 임베딩 모델, 하늘색은 검색/파싱 도구를 의미한다.  

### 흐름 설명

1. **건물 지식 준비**

   건물의 공지·규정·매뉴얼을 Docling으로 구조화하고 전처리, 민감정보 마스킹, 청킹을 수행한다. 이후 BGE-M3로 임베딩하여 Qdrant 문서 DB에 저장한다.

2. **입주민 실시간 대화**

   AI Agent가 사용자 요청을 건물 질의, 민원, 불명확 경로로 분기한다. 건물 질의는 Qdrant에서 관련 문서를 검색하여 근거 기반 답변을 생성한다. 민원 경로에서는 입주민 요청을 민원 접수와 해결 가이드로 다시 분기한다.

3. **민원 접수 및 해결 가이드**

   민원 접수 시 텍스트를 분석하고, 사진이 포함된 경우 VLM으로 이미지를 추가 분석하여 민원 카드를 생성한다. 실제 민원 저장은 입주민의 최종 확인 이후 백엔드가 수행한다.

   해결 가이드 요청 시 Qdrant 문서 DB, 민원 DB, SearXNG 검색 결과를 통합하여 근거 기반 해결 가이드를 생성한다.

4. **관리자 인사이트**

   스케줄러가 정기 분석을 시작하면 백엔드가 인사이트 유형별 민원 날짜 범위를 설정하고 민원 DB에 데이터를 요청한다. 집계된 민원 후보를 기반으로 LLM이 인사이트를 생성하고, 결과를 스냅샷으로 저장하여 관리자 대시보드에 제공한다.

## 4. 자체 서빙과 상용 API 비교

모델별 성능과 상세 선정 근거는 [모델 추론 성능 최적화 문서](https://github.com/100-hours-a-week/KTB4-19th-wiki/wiki/%5BAI%5D-%EB%AA%A8%EB%8D%B8-%EC%B6%94%EB%A1%A0-%EC%84%B1%EB%8A%A5-%EC%B5%9C%EC%A0%81%ED%99%94)에서 다룬다. 본 문서에서는 서비스 운영 관점에서 각 기술의 운영 방식과 자체 서빙·상용 API 선택 기준을 비교한다.

### 4.1 도구별 운영 방식

| 분류 | 대상 | 자체 서빙 대안의 장점 | 외부 API·관리형 서비스 활용의 장점 | 선택 및 이유 |
| --- | --- | --- | --- | --- |
| 문서 파싱 | Docling | 원문 문서를 외부로 전송하지 않으며 호출당 비용이 없음 | 별도 파싱 서버와 실행 환경을 관리할 필요가 없음 | **내부 실행.** 원문을 내부에서 처리하고 파싱 결과를 반복 활용하기 위해 선택 |
| 임베딩 모델 | BGE-M3 | 문서와 임베딩 데이터를 내부에서 관리하고 반복 호출 비용을 줄일 수 있음 | 별도 모델 서빙 환경과 연산 자원을 관리할 필요가 없음 | **자체 서빙.** 문서 인덱싱과 사용자 질의에서 반복 호출되므로 비용과 데이터 통제를 고려하여 선택 |
| LLM | GPT-5 nano | 오픈소스 LLM을 자체 서빙하면 데이터 통제력을 높이고 대량 사용 시 요청당 비용을 줄일 수 있음 | GPU와 모델 서버 없이 빠르게 도입하고 안정적인 답변 품질을 확보할 수 있음 | **V1·V2 상용 API.** 초기 GPU 인프라 구축보다 Agent 의도 분기와 답변 생성 기능의 빠른 구현을 우선 |
| VLM | GLM-5.3-Flash | 자체 VLM을 운영하면 민원 이미지를 내부에서 처리하고 장기 API 비용을 줄일 수 있음 | 별도 GPU 없이 민원 이미지 분석 기능을 빠르게 도입할 수 있음 | **V1 상용 API.** 초기 호출량에서는 자체 VLM 인프라를 운영하는 것보다 부담이 적음 |
| V2 VLM | Qwen3-VL-8B 또는 4B | 민원 이미지를 내부에서 처리하고 외부 API 의존도와 반복 호출 비용을 줄일 수 있음 | 외부 API를 사용하면 별도 GPU와 모델 최적화·운영이 불필요함 | **V2 자체 서빙 후보.** 성능을 우선하면 8B, GPU 메모리와 응답 지연 최적화가 더 중요하면 4B를 검토 |
| 웹 검색 | SearXNG | 검색 질의를 내부에서 관리하고 특정 검색 API에 대한 의존도를 낮출 수 있음 | 별도 검색 인스턴스를 운영하지 않고 공급자의 검색 인프라를 활용할 수 있음 | **자체 호스팅.** 검색 질의 통제와 비용 예측 가능성을 고려하여 선택 |

### 4.2 호출 제한 및 지연 시간

상용 API는 요청 수, 토큰 처리량, 동시 요청 수 제한의 영향을 받는다. AI 서비스는 모델별 동시 요청 수를 제한하고 HTTP `429` 또는 일시적인 `5xx` 오류가 발생하면 최대 3회 재시도한다.

모든 외부 요청에 타임아웃을 적용하여 요청이 무한정 대기하지 않도록 한다.

문서 파싱과 문서 임베딩은 사용자 응답 과정과 분리하여 비동기로 처리한다. LLM 답변은 스트리밍 방식으로 전달하고, VLM과 SearXNG는 민원 이미지 또는 해결 가이드 요청이 있는 경우에만 호출하여 지연 시간과 비용을 줄인다.

### 4.3 데이터 보안

Docling, BGE-M3, SearXNG는 내부에서 운영하여 문서 원문, 임베딩 데이터와 검색 질의를 내부에서 관리한다.

GPT-5 nano와 GLM-5.3-Flash 호출 시에는 답변 생성이나 이미지 분석에 필요한 최소 데이터만 전달한다. API 키는 서버에서 관리하고 로그에 기록하지 않는다. 민감 문서 또는 개인정보가 포함된 이미지는 가능한 범위에서 마스킹한 후 전송한다.


### 4.4 캐시 및 Fallback 전략

| 대상 | 캐시 기준 | Fallback |
| --- | --- | --- |
| Docling | 파일 해시 | 파싱 실패 시 재시도하고 최종 실패 시 문서 처리 실패 상태로 기록 |
| BGE-M3 | 문서 청크 해시와 모델 버전 | 임베딩 실패 시 해당 문서의 인덱싱을 보류하고 재처리 |
| GPT-5 nano | 질문, 검색 문서 버전, 모델 버전이 동일한 경우 | 재시도 후 실패 시 검색된 근거 문서와 출처만 제공 |
| GLM-5.3-Flash | 이미지 해시, 분석 프롬프트, 모델 버전 | 이미지 분석 없이 텍스트 기반 민원 카드를 생성하고 입주민에게 추가 확인 요청 |
| Qwen3-VL | 이미지 해시, 분석 프롬프트, 모델 버전 | 자체 모델 장애 시 보안 정책이 허용하는 범위에서 GLM-5.3-Flash API 사용 |
| SearXNG | 검색 질의에 짧은 TTL 적용 | 내부 문서 검색 결과만 사용하고 최신 웹 정보 제한 안내 |

캐시는 동일한 입력에 대한 중복 호출을 줄여 비용과 응답 시간을 낮춘다. 웹 검색과 최신 정보에는 짧은 TTL을 적용해 오래된 결과가 제공되지 않도록 한다.

## 5. 운영 및 확장 계획

### 5.1 외부 호출 관리

AI 서비스는 외부 호출마다 타임아웃, 최대 3회 재시도, 동시 요청 제한을 적용한다. 호출 성공률, 평균 및 P95 지연 시간, 429·5xx 오류율, 재시도 횟수, 캐시 적중률, 토큰 사용량을 기록한다.

문서 파싱과 임베딩 생성은 비동기 작업으로 처리해 대용량 문서가 질의응답 속도에 영향을 주지 않도록 한다. 모델 API 장애가 장시간 지속되면 해당 기능을 제한한다. 사용자에게는 현재 제공 가능한 결과의 범위를 안내한다.

### 5.2 신규 도구 및 모델 추가

새로운 도구나 API는 기존 호출 로직과 분리해 AI 서비스에 추가한다. 요청 검증, 오류 처리, 타임아웃, 재시도 정책은 동일하게 적용한다. 결과는 AI 서비스가 사용하는 형식으로 변환한다.

모델을 교체할 때는 기존 모델과 신규 모델을 함께 평가한다. 답변 품질, 응답 지연, GPU 사용량, 오류율, 호출 비용이 기준을 충족하는지 확인한 뒤 전환한다. Qwen3-VL도 같은 방식으로 GLM-5.3-Flash와 비교한다.

### 5.3 기대 효과

- **확장성:** 문서 파싱, 임베딩, LLM, VLM, 웹 검색 도구를 독립적으로 추가하거나 교체할 수 있다.
- **유지보수성:** 외부 호출의 인증, 오류 처리, 재시도 정책을 일관되게 관리할 수 있다.
- **비용 효율성:** 반복 사용되는 파싱·임베딩·검색은 자체 서빙하고 초기 GPU 부담이 큰 LLM·VLM은 상용 API로 운영한다.
- **성능 효율성:** 비동기 처리, 조건부 호출, 캐시를 통해 응답 지연과 중복 연산을 줄인다.
- **보안성:** 원문 문서와 임베딩은 내부에서 처리하고 상용 API에는 필요한 최소 데이터만 전달한다.