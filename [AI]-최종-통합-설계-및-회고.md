# 최종 통합 설계 및 회고

이 문서는 아래 7개 설계 문서에서 각각 결정한 내용을 하나의 아키텍처로 통합하고, 설계와 실제 구현 사이의 간극을 점검한 뒤, 프로젝트 회고와 향후 계획을 정리한다.

| 단계 | 문서 |
| --- | --- |
| 1 | [모델 API 설계](<[AI]-모델-API-설계>) |
| 2 | [모델 추론 성능 최적화](<[AI]-모델-추론-성능-최적화>) |
| 3 | [서비스 아키텍처 모듈화](<[AI]-서비스-아키텍처-모듈화>) |
| 4 | [멀티스텝 AI 파이프라인 구현 검토](멀티스텝-AI-파이프라인-구현-검토) |
| 5 | [데이터·컨텍스트 보강 설계](데이터-컨텍스트-보강-설계) |
| 6 | [표준화된 도구 통합 및 외부 API 활용 설계](표준화된-도구-통합-및-외부-API-활용-설계) |
| 7 | [서비스 인프라 확장성과 모니터링 설계](서비스-인프라-확장성과-모니터링-설계) |

각 문서는 특정 관점(계약, 지연, 모듈 경계, 파이프라인 순서, 검색, 도구, 인프라)에서 같은 서비스를 다뤘다. 이 문서는 그 결정들이 서로 충돌 없이 하나로 맞물리는지, 그리고 문서의 설계가 실제 코드에 얼마나 반영됐는지를 확인한다.

---

## 1. 최종 통합 아키텍처

### 1.1 전체 구조

```mermaid
flowchart TB
    subgraph CLIENT["사용자·관리자"]
        RESIDENT["입주민"]
        ADMIN["관리자"]
        FE["Frontend"]
    end

    subgraph SVC["서비스 운영 영역 (백엔드)"]
        BE["Backend<br/>인증 · 대화 상태 · 민원 저장"]
        SCHED["Scheduler<br/>05:00 KST"]
        MYSQL[("MySQL<br/>민원 · 처리 이력")]
        SNAP[("Insight Snapshot")]
    end

    subgraph AI_CPU["AI (RunPod CPU)"]
        CONVERSE["POST /converse"]
        INDEX_API["POST /indexing/jobs"]
        INSIGHT_API["POST /insights/generate<br/>(설계 완료 · 미구현)"]
        HEALTH["GET /health"]

        AGENT["AI Agent<br/>의도 라우팅 · 상태 전이"]
        CI["Complaint Intelligence<br/>텍스트+이미지 추출 · draft 병합"]
        KR["Knowledge Retrieval<br/>하이브리드 검색 · 근거 판정"]
        IA["Insight Analyzer<br/>(설계 완료 · 미구현)"]
        INDEXING["Document Indexing<br/>파싱 · 마스킹 · 청킹 · 임베딩"]

        BGE["BGE-M3<br/>dense+sparse 임베딩"]
        SEARX["SearXNG<br/>보조 웹 검색"]

        CONVERSE --> AGENT
        AGENT -->|complaint| CI
        AGENT -->|knowledge| KR
        INDEX_API --> INDEXING
        INSIGHT_API -.-> IA
        KR --> BGE
        KR -.근거 부족.-> SEARX
        INDEXING --> BGE
    end

    subgraph AI_GPU["모델 추론 (v1: 외부 API / v2: RunPod GPU)"]
        TXT["텍스트 분석<br/>v1 GPT-5 nano → v2 Qwen3-VL-8B"]
        VLM["이미지 분석<br/>v1 GLM-5.3-Flash → v2 Qwen3-VL-8B"]
    end

    subgraph KNOWLEDGE["건물 지식"]
        VDB[("Qdrant<br/>문서 청크 + QA 해결 이력<br/>building_id 격리")]
    end

    RESIDENT --> FE
    ADMIN --> FE
    FE -->|대화| BE
    FE -->|문서 업로드| BE
    BE -->|① 동기| CONVERSE
    BE -->|② 비동기| INDEX_API
    BE -.③ 정기.-> INSIGHT_API
    SCHED --> BE

    CI --> TXT
    CI --> VLM
    KR --> TXT

    KR <--> VDB
    INDEXING --> VDB

    AGENT -->|답변 · draft · citations| BE
    BE -->|접수 확인 후 저장| MYSQL
    BE -.검증 후 저장.-> SNAP
    IA -.후보.-> BE
    MYSQL -.답변완료 QA 재색인.-> INDEX_API

    HEALTH -.상태 확인.-> BE

    classDef endpoint fill:#FFF3BF,stroke:#F59F00,stroke-width:3px,color:#1F2937;
    classDef backend fill:#E0F2FE,stroke:#0284C7,stroke-width:2px,color:#0F172A;
    classDef module fill:#F3E8FF,stroke:#9333EA,stroke-width:1.5px,color:#2E1065;
    classDef data fill:#DCFCE7,stroke:#16A34A,stroke-width:1.5px,color:#14532D;
    classDef trigger fill:#F1F5F9,stroke:#64748B,stroke-width:1.5px,color:#0F172A;
    classDef model fill:#FEF3C7,stroke:#D97706,stroke-width:2px,color:#78350F;
    classDef pending stroke-dasharray: 4 4;

    class CONVERSE,INDEX_API,HEALTH endpoint;
    class INSIGHT_API,IA,pending pending;
    class BE,MYSQL,SNAP backend;
    class AGENT,CI,KR,INDEXING module;
    class VDB data;
    class RESIDENT,ADMIN,FE,SCHED trigger;
    class TXT,VLM,BGE,SEARX model;
```

> 점선 테두리(`insights` API, `Insight Analyzer`)는 6·7단계 문서에서 설계는 확정했지만 `ai/src/zipsai`에 아직 라우터·모듈이 없는 부분이다. 3.2절에서 이 간극을 별도로 정리한다.

### 1.2 구성요소별 도입 이유와 효과

| 구성요소 | 어느 단계에서 도입했나 | 도입 이유 | 실제 효과 |
| --- | --- | --- | --- |
| `converse` / `indexing/jobs` / `insights/generate` 3개 API + `health` | 1단계 | 실시간 대화, 배경 색인, 정기 배치는 호출 주체·응답 시간 요구가 다르다 | 동기/비동기/배치를 같은 계약 안에서 명확히 분리해, 백엔드가 각 호출의 완료 시점을 다르게 다룰 수 있다 |
| AI Agent (의도 라우팅) → Complaint Intelligence / Knowledge Retrieval 함수 호출 | 3·4단계 | 민원·질의·인사이트는 입력 형태와 실패 처리 방식이 다른 별도 관심사다 | 한 모듈을 수정해도 다른 모듈의 인터페이스 계약이 유지되면 나머지 코드를 건드릴 필요가 없다 (3단계 시나리오 1·3·4에서 검증) |
| Pydantic 기반 결정적 검증 (`missing_fields`, schema) | 4단계 | 민원 필수 필드·통계 수치를 모델 출력에만 의존하면 통제할 수 없다 | 카드 필드 누락이나 JSON 파싱 실패를 모델이 아니라 코드가 판정하므로 재현 가능한 실패 원인 추적이 가능하다 |
| BGE-M3 dense+sparse 하이브리드 + RRF 융합 + `building_id` payload 필터 | 5단계 | 조번호·금액 등 어휘 정확 일치가 필요한 질의가 규정 문서에 많고, 다른 건물 문서가 섞이면 그대로 오답이 된다 | 모델 추가 없이 두 검색 방식을 확보했고, 컬렉션을 나누지 않고도 건물 격리를 필수 조건으로 만족시켰다 |
| QA 해결 이력 재색인 루프 | 5단계 | 초기 문서만으로는 커버리지가 제한적이다 | 답하지 못한 질문이 관리자 답변을 거쳐 같은 색인 경로로 돌아오므로, 운영 기간이 쌓일수록 지식이 스스로 늘어나는 구조를 얻었다 |
| REST 기반 도구 통합, MCP 미도입 | 6단계 | 도구 호출 흐름이 사전에 고정되어 있고 Agent가 런타임에 새 도구를 탐색하지 않는다 | MCP 서버·클라이언트 운영 부담 없이 같은 목표(도구 교체 시 영향 범위 최소화)를 REST 인터페이스로 달성했다 |
| 이미지 리사이즈(O4) → Prefix Cache(O1) → `max_tokens` 제한(O6) 순 적용 | 2단계 | 사진 민원이 호출 비중과 단건 비용이 가장 크므로 최우선 대상이다 | 계획 단계 추정으로 S5(사진 3장) TTFT를 14.8초→1.0초로 줄이는 효과가 가장 크다 (실측은 3.2절 참고) |
| RunPod CPU/GPU 분리 + 오토스케일 0~2 워커 | 7단계 | GPU는 이미지·VLM 추론에만 필요하고 인증·CRUD는 CPU로 충분하다 | 트래픽이 낮은 현재 규모(월 189건 추정)에서 GPU 비용을 0에 가깝게 유지하면서, 병목이 확인된 구성요소만 개별적으로 확장할 수 있는 경로를 확보했다 |

### 1.3 v1 → v2 전환 축

세 문서(2·6·7단계)가 공통으로 다루는 v1→v2 전환은 하나의 축으로 요약된다.

| 축 | v1 | v2 | 전환 조건 |
| --- | --- | --- | --- |
| 텍스트·질의 모델 | GPT-5 nano (API) | Qwen3-VL-8B (자체 서빙, RunPod RTX 4090 + vLLM) | 서비스 파이프라인 검증 완료 후 |
| 이미지 모델 | GLM-5.3-Flash (API) | Qwen3-VL-8B (동일 모델, 이미지 입력) | 단일 VLM으로 텍스트·이미지를 함께 처리해 GPU 적재 부담을 줄인 뒤 |
| 재순위·양자화·LLM/VLM 분리 | 미도입 | 조건부 도입 검토 | Recall@5·TPOT·VRAM 게이트를 실측으로 반복 미달할 때만 |

이 전환은 "먼저 빠르게 검증하고, 병목이 실측되면 그 부분만 최적화한다"는 하나의 원칙(2·7단계 공통)을 따른다.

---

## 2. 단계별 설계 적용 결과 요약표

| 단계 | 핵심 결정 | 기대 효과 | 현재 상태 |
| --- | --- | --- | --- |
| 1. 모델 API 설계 | `converse`(동기) / `indexing/jobs`(비동기 202) / `insights/generate`(배치) 3개 엔드포인트, 공통 오류 코드 체계, `draft_patch` 방식 부분 갱신 | 백엔드·AI 간 계약을 기준으로 병렬 개발, AI는 상태를 소유하지 않아 재시도·장애 복구가 단순해짐 | `converse`·`indexing/jobs`·`health` 구현 완료. `insights/generate`는 계약만 정의, 라우터 미구현 |
| 2. 모델 추론 성능 최적화 | S1~S5 시나리오·TTFT/TPOT/E2E 지표 정의, O4→O1→O6→O5→O3→O7 순 최적화 적용 계획 | 사진 입력·반복 prompt·출력 길이부터 줄여 지연을 단계적으로 낮춤 | 시나리오·목표치는 설계 단계 추정. RTX 4090 실측, vLLM 서빙 전환은 착수 전 |
| 3. 서비스 아키텍처 모듈화 | 백엔드/AI 서비스 분리, AI 내부를 민원 분석·건물 질의·인사이트 3모듈로 분리, 분리 기준 4가지(변경 주기·자원·장애 전파·데이터 소유권) 명시 | 모델 교체·장애가 서비스 전체로 전파되지 않음, 모듈별 독립 배포 가능 | API·모듈 경계는 계약대로 반영. `ai-api`/`embedding`을 별도 배포 단위(Compose peer service)로 분리하는 작업이 진행 중 |
| 4. 멀티스텝 AI 파이프라인 구현 검토 | 대화·문서색인·인사이트 3파이프라인, 텍스트 추출→이미지 분석→병합→결정적 검증→확인의 순차 구조 | 근거 없는 답변·필수 필드 누락을 코드 레벨에서 차단, 한 단계 실패가 전체 파이프라인을 막지 않음 | 대화 파이프라인(라우팅→민원 수집→병합→검증)과 문서색인 파이프라인(파싱→마스킹→청킹→임베딩→적재) 구현·유닛 테스트 완료. 인사이트 파이프라인은 설계만 |
| 5. 데이터·컨텍스트 보강 설계 | 파인튜닝 대신 검색 증강, BGE-M3 dense+sparse + RRF, 청크 400자/겹침 50자, `building_id` 격리, 근거 충분성 임계값 판정 | 건물 추가 시 재학습 불필요, 근거 없는 응답을 구조적으로 차단, 오래될수록 지식이 늘어나는 구조 | 색인 파이프라인(파싱·마스킹·청킹·임베딩·적재) 구현 및 e2e 스모크 테스트 통과. 하이브리드 검색·근거 판정·평가셋(30문항) 실측은 미착수 |
| 6. 표준화된 도구 통합 및 외부 API 활용 설계 | MCP 미도입(고정 호출 흐름), 도구별 self-host/API 선택 기준, 캐시·fallback 표 | 도구 교체·추가가 기존 호출 로직에 영향을 주지 않음, 장애 시 축소 운영 경로 확보 | 문서 파싱·임베딩 클라이언트·LLM 통합 모듈(`integrations/`) 구현. SearXNG·재시도/캐시 정책은 설계 단계 |
| 7. 서비스 인프라 확장성과 모니터링 설계 | RunPod CPU/GPU 분리, 오토스케일 0~2 워커, 4대 우선 지표(p95·오류율·GPU 대기·VRAM/OOM), k6 부하테스트 계획 | 트래픽 10배·100배 증가에도 병목 지점만 순차 확장 가능한 구조 확보 | 배포 전 단계로 실측치 없음. 로컬 Compose 스택(qdrant·embedding·zipsai-api) 통합은 진행 중 |

---

## 3. 현재 완성된 시스템의 성능·품질 평가

### 3.1 기능 구현 수준

| 파이프라인 | 코드 근거 | 검증 수단 |
| --- | --- | --- |
| 대화 라우팅·명확화(clarify) | `orchestration/graph.py`, `orchestration/intent.py`, `orchestration/clarify.py` | `test_graph.py`, `test_intent.py`, `test_clarify.py`, `test_converse.py`, `test_converse_api.py` |
| 민원 텍스트·이미지 분석 | `complaint/node.py`, `complaint/prompts.py`, `complaint/state.py`, `integrations/vlm.py` | `test_complaint_extraction.py` (현재 브랜치에서 구현 중) |
| 문서 색인(파싱→마스킹→청킹→임베딩→적재) | `indexing/parse.py`, `indexing/mask.py`, `indexing/chunk.py`, `indexing/embed.py`, `indexing/upsert.py`, `indexing/pipeline.py` | `test_document_parsing.py`, `test_pii_masking.py`, `test_chunking.py`, `test_embedding*.py`, `test_upsert.py`, `test_pipeline.py`, 그리고 실제 Qdrant·임베딩 서비스 대상 `evals/e2e/indexing_smoke.py` |
| 건물 질의·RAG 근거 판정 | `knowledge/node.py` | 스텁 수준(9줄), 하이브리드 검색·근거 임계값 로직 미구현 |
| 관리자 인사이트 | — | 라우터·모듈 없음. 설계 문서(1·3·4·6단계)의 계약만 존재 |

**결론:** 대화 진입점과 문서 색인 파이프라인은 설계한 계약대로 동작하는 코드와 유닛·e2e 테스트를 갖췄다. 건물 질의(RAG)와 인사이트는 설계는 끝났지만 구현은 아직 시작 단계다.

### 3.2 성능 평가 — 설계 추정치와 실측의 간극

2·7단계 문서 모두 **"측정하지 않은 값을 실측처럼 쓰지 않는다"**는 원칙을 스스로 명시했다. 이 문서도 같은 기준을 따른다.

| 항목 | 상태 |
| --- | --- |
| S1~S5 TTFT/E2E 목표치 (예: S5 사진 3장 27.3초→11.0초) | 모델 스펙과 GPU 공개 지표 기반 **계획 단계 추정치**. RTX 4090 + vLLM 서빙 자체가 아직 구축되지 않아 실측 불가 |
| k6 부하테스트 (S1/S3/S5, 동시 요청 1·2·4) | 테스트 계획과 결과 기록표만 존재. "v3 서버 배포 전"이므로 실행 이력 없음 |
| RAG 평가셋 (Recall@5, 건물 격리 정확도, 회피 정확도 등, 질문 30건) | 평가 셋 구성만 정의. 실행 전 |
| 관리자 인사이트 정확도 | 모듈 미구현으로 평가 대상 없음 |
| 유닛·e2e 테스트 통과 여부 | `ai/tests/unit` 18개 파일이 색인·대화·계약 검증 경로를 커버. `pytest` 결과는 코드 정확성의 근거가 되지만 지연·처리량의 근거는 아니다 |

**품질 가드 자체는 설계에 코드로 내려와 있다.** RAG는 "근거 블록에 없으면 추측하지 않는다"는 규칙을, 민원 분석은 Pydantic 스키마 검증을, 인사이트는 "LLM은 통계를 계산하지 않는다"는 역할 분리를 각각 코드/프롬프트 레벨의 게이트로 정의했다. 다만 이 게이트들이 실제 트래픽에서 얼마나 자주 발동하는지는 아직 측정할 트래픽 자체가 없다.

---

## 4. 프로젝트 회고

### 4.1 잘 작동한 결정


### 4.2 실제로 부딪힌 문제와 대응


### 4.3 배우고 얻은 것

---

## 5. 향후 개선 제안 및 계획

우선순위는 "지금 트래픽에서 실제로 막히는 지점부터"라는 7단계의 원칙을 그대로 따른다.

| 우선순위 | 항목 | 내용 |
| --- | --- | --- |
| 1 | `converse`의 건물 질의(RAG) 경로 구현 | `knowledge/node.py`를 5단계 설계(하이브리드 검색·RRF 융합·근거 충분성 판정)대로 채운다. 현재 스텁 상태라 v1 기능 중 유일하게 코드가 없는 대화 경로다 |
| 2 | RAG 평가셋 30문항 실행 | Recall@5·건물 격리 정확도·회피 정확도를 실측하고, 6.3절의 조정 순서(청킹→하이브리드 가중치→재순위)를 따라 임계값을 확정한다 |
| 3 | `insights/generate` 구현 | 설계는 끝났으므로 백엔드의 두 기간 민원 조회 계약에 맞춰 라우터와 Insight Analyzer를 추가한다 |
| 4 | 서비스 레이아웃 분리 마무리 | `docs/superpowers/plans/2026-09-22-service-layout.md`의 남은 태스크(Compose 통합, `.dockerignore` 격리)를 완료해 `ai-api`/`embedding`을 독립 배포 단위로 만든다 |
| 5 | k6 부하테스트 1회 실행 | S1·S3·S5 시나리오로 실제 p50/p95를 얻어 2단계 추정치를 실측으로 교체한다. 이 실측 없이는 v2(자체 서빙) 전환 여부를 판단할 근거가 없다 |
| 6 | 인덱싱 실패 상태를 백엔드 ERD에 반영 | 09-18.md에서 V2로 미룬 항목. 관리자가 실패 문서를 화면에서 확인할 수 있어야 한다 |

장기적으로는 2단계 문서의 "추가 검토 항목"(재순위 모델, 4-bit 양자화, LLM/VLM 분리)을 실측 게이트가 반복 미달할 때만 순서대로 검토한다. 여러 최적화를 동시에 넣지 않는 것은 5단계 문서가 강조한 것과 같은 이유다 — 무엇이 효과가 있었는지 알 수 없게 되기 때문이다.

---

## 6. 결론
