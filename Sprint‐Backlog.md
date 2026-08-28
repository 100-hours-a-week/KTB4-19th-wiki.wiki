# 스프린트 백로그

## V1 — 대화형 민원 접수 MVP

> 사진/텍스트 민원을 AI가 구조화하여 실제 민원으로 등록하고,
> 건물 관련 질문에는 RAG를 통해 답변하는 MVP를 구현합니다.

| 이름 | 기간 | 담당자 |
| --- | --- | --- |
| 민원 Taxonomy 및 Structured Output Schema 설계 | 9/14 ~ 9/15 | kaia.baek |
| VLM Baseline 비교 및 이미지·텍스트 민원 구조화 구현 | 9/16 ~ 9/20 | kaia.baek |
| RAG 문서 Parsing·Chunking·Embedding 설계 및 Retrieval Baseline 구현 | 9/14 ~ 9/20 | linda.hwang |
| Agent State·Tool Interface 및 AI↔Backend API Schema 정의 | 9/14 ~ 9/20 | kaia.baek, linda.hwang |
| 민원 분석 Pipeline 고도화 및 Output Validation 구현 | 9/21 ~ 9/24 | kaia.baek |
| 민원 등록 Backend API 연동 및 VLM Tool 연결 | 9/25 ~ 9/27 | kaia.baek |
| RAG Ingest Pipeline 및 Retrieval→Generation 연결 | 9/21 ~ 9/27 | linda.hwang |
| Main Agent Routing 및 VLM·RAG Tool 통합 | 9/26 ~ 9/27 | kaia.baek, linda.hwang |
| 민원·RAG 테스트셋 구축 및 V1 E2E 통합 검증 | 9/21 ~ 9/27 | kaia.baek, linda.hwang |
| VLM 구조화 품질 평가 및 실패 케이스 개선 | 9/28 ~ 9/30 | kaia.baek |
| RAG Retrieval·Generation 품질 평가 및 실패 케이스 개선 | 9/28 ~ 9/30 | linda.hwang |
| AI→Backend→UI E2E 검증 및 V1 배포 안정화 | 10/1 ~ 10/2 | kaia.baek, linda.hwang |

## V2 — Agentic 민원 처리

> Agent가 민원에 필요한 정보가 충분한지 판단하고 추가 정보를 수집하며,
> 상황에 따라 RAG·RDB·History·Web·Service Tool을 선택하여 민원 처리를 진행합니다.

| 이름 | 기간 | 담당자 |
| --- | --- | --- |
| 민원 긴급도·심각도 및 정보 충분성 판단 기준 설계 | 10/6 ~ 10/8 | kaia.baek |
| 추가 질문·이미지/텍스트 불일치 등 Multi-turn Triage 정책 설계 | 10/6 ~ 10/8 | kaia.baek |
| Complaint Agent Workflow 및 Tool 역할 정의 | 10/6 ~ 10/8 | linda.hwang |
| RAG·RDB·History·Web Tool 선택 및 Fallback 정책 설계 | 10/6 ~ 10/8 | linda.hwang |
| Complaint State·Triage Schema 및 Multi-turn 상태 관리 구조 정의 | 10/6 ~ 10/8 | kaia.baek, linda.hwang |
| Multi-turn 민원 Agent 및 추가 정보 수집 로직 구현 | 10/12 ~ 10/16 | kaia.baek |
| 추가 입력 기반 민원 정보 업데이트 및 긴급도 재평가 구현 | 10/12 ~ 10/16 | kaia.baek |
| RAG·RDB·Complaint History·Web Tool 연동 및 Orchestration 구현 | 10/12 ~ 10/16 | linda.hwang |
| Query 기반 Tool Selection 및 Tool Fallback 구현 | 10/12 ~ 10/16 | linda.hwang |
| Conversation State·Tool Calling·Backend Workflow 통합 | 10/12 ~ 10/18 | kaia.baek, linda.hwang |
| Triage 및 정보 충분성 판단 품질 평가·실패 케이스 개선 | 10/19 ~ 10/21 | kaia.baek |
| Tool Routing·Fallback 및 Agent 응답 품질 평가·개선 | 10/19 ~ 10/21 | linda.hwang |
| Complaint Workflow·민원 상태 전이·Service Tool E2E 검증 | 10/19 ~ 10/23 | kaia.baek, linda.hwang |
| V2 Agentic 민원 처리 배포 및 안정화 | 10/22 ~ 10/23 | kaia.baek, linda.hwang |

## V3 — 관리자 Intelligence 및 Action Agent

> 축적된 민원과 처리 데이터를 활용하여 유사·반복 문제를 탐지하고,
> 건물 단위 Insight와 예방적 추천을 생성하여 관리자 Action까지 연결합니다.

| 이름 | 기간 | 담당자 |
| --- | --- | --- |
| 과거 민원 데이터셋 정리 및 유사 민원 검색 Baseline 구현 | 10/26 ~ 10/28 | kaia.baek |
| 민원 Embedding·Metadata 결합 및 반복 문제 탐지 기준 설계 | 10/26 ~ 10/30 | kaia.baek |
| Operational Knowledge 구조 및 과거 민원·처리 결과 Retrieval 설계 | 10/26 ~ 10/30 | linda.hwang |
| Building·History·Operational Knowledge를 Agent Context로 연결 | 10/26 ~ 10/30 | linda.hwang |
| 민원 분석 결과 Interface 및 Dashboard 연동 Schema 정의 | 10/29 ~ 11/1 | kaia.baek, linda.hwang |
| 유사 민원 검색 고도화 및 민원 Clustering 구현 | 11/2 ~ 11/4 | kaia.baek |
| 시간·위치·유형 기반 반복 문제 및 건물 단위 문제 탐지 구현 | 11/2 ~ 11/6 | kaia.baek |
| Building·Operational·Common Knowledge 계층화 및 Context 확장 | 11/2 ~ 11/4 | linda.hwang |
| 관리자 Insight 생성 RAG·Agent 및 분석 Workflow 구현 | 11/2 ~ 11/6 | linda.hwang |
| 건물 Insight Dashboard 및 추천·알림 Interface 연결 | 11/5 ~ 11/8 | kaia.baek, linda.hwang |
| 유사도·반복 문제 탐지 성능 평가 및 실패 케이스 개선 | 11/9 ~ 11/11 | kaia.baek |
| Operational Knowledge 기반 Agent 및 Action Tool 고도화 | 11/9 ~ 11/11 | linda.hwang |
| 예방적 추천 및 관리자 승인 기반 Action 연결 | 11/9 ~ 11/13 | kaia.baek, linda.hwang |
| Agent Evaluation Pipeline 및 Task Success·Tool Selection 평가 | 11/9 ~ 11/13 | kaia.baek, linda.hwang |
| V3 Insight→추천→Action E2E 검증 및 최종 배포 안정화 | 11/12 ~ 11/13 | kaia.baek, linda.hwang |

# 백엔드


## 설계 — 공통

| 이름 | 기간 | 담당자 |
| --- | --- | --- |
| 서비스 기획 및 기술 스택 검토 | 8/24 ~ 8/28 | russell, mark, luna |
| 화면 설계서·기능 정의서 작성 및 리뷰 | 8/31 ~ 9/11 | russell, mark, luna |
| DB 스키마 및 ERD 확정 | 9/7 ~ 9/9 | russell, mark, luna |
| API 설계 및 AI 서버 연동 인터페이스 합의 | 9/8 ~ 9/11 | russell, mark, luna |

## V1 — 핵심 서비스 기능 MVP

> 사용자 인증과 역할별 회원가입을 구현하고,
> 민원·공지·입주민 관리·홈·마이페이지 등 서비스 핵심 기능을 완성합니다.

| 이름 | 기간 | 담당자 |
| --- | --- | --- |
| 로그인 기능 구현 | 9/16 ~ 9/17 | russell |
| 관리자 회원가입 구현 | 9/17 ~ 9/21 | russell |
| 입주민 회원가입 구현 | 9/22 ~ 9/24 | russell |
| 관리자 마이페이지 구현 | 9/25 ~ 9/28 | russell |
| 입주민 마이페이지 구현 | 9/29 ~ 10/2 | russell |
| 민원 접수 기능 구현 | 9/16 ~ 9/21 | mark |
| 민원 상세 조회 및 처리 상태 화면 구현 | 9/22 ~ 9/26 | mark |
| 민원 목록 및 상태별 조회 기능 구현 | 9/27 ~ 10/2 | mark |
| 관리자 입주민 관리 기능 구현 | 9/16 ~ 9/21 | luna |
| 공지사항 등록·목록·상세 기능 구현 | 9/22 ~ 9/26 | luna |
| 관리자·입주민 역할별 홈 화면 구현 | 9/28 ~ 10/1 | luna |
| V1 핵심 기능 E2E 검증 및 배포 안정화 | 10/1 ~ 10/2 | russell, mark, luna |

## V2 — 검색·인증·민원 처리 고도화

> 민원과 공지사항 검색 기능을 도입하고 인증 구조를 고도화하며,
> 반복 민원·비동기 민원 처리·이벤트 관리 기능을 추가합니다.

| 이름 | 기간 | 담당자 |
| --- | --- | --- |
| 민원·공지사항 기본 검색 기능 구현 | 10/3 ~ 10/12 | russell |
| LIKE '%단어%' 기반 Full Table Scan 실행 계획 및 성능 분석 | 10/3 ~ 10/6 | russell |
| FULLTEXT INDEX 기반 검색 쿼리 및 인덱스 적용 | 10/6 ~ 10/9 | russell |
| LIKE와 FULLTEXT INDEX 검색 성능 비교 | 10/9 ~ 10/10 | russell |
| k6 기반 검색 기능 성능 분석 및 부하 테스트 | 10/10 ~ 10/12 | russell |
| JWT Refresh Token Redis 저장 구조 구현 | 10/3 ~ 10/8 | russell |
| Redis EXPIRE 기반 Refresh Token TTL 관리 및 인증 성능 개선 | 10/3 ~ 10/8 | russell |
| OAuth 2.0 카카오 로그인 연동 | 10/9 ~ 10/13 | russell |
| 관리 인사이트 신규 개발 | 10/13 ~ 10/23 | russell |
| 반복 민원 그룹화 기능 구현 | 10/3 ~ 10/12 | mark |
| 민원 유형·위치·내용 기반 반복 민원 그룹 생성 | 10/3 ~ 10/8 | mark |
| 반복 민원 그룹 목록·상세 및 기존 민원 연결 | 10/8 ~ 10/12 | mark |
| 민원 접수 비동기 처리 고도화 | 10/13 ~ 10/23 | mark |
| 이미지·텍스트 분석과 민원 등록 처리 분리 | 10/13 ~ 10/17 | mark |
| 비동기 작업 진행·완료·실패 상태 관리 | 10/17 ~ 10/20 | mark |
| 중복 요청 방지·실패 작업 재처리 및 안정화 | 10/20 ~ 10/23 | mark |
| 이벤트 관리 기능 구현 | 10/3 ~ 10/23 | luna |
| 관리자 이벤트 등록·수정·삭제 기능 구현 | 10/3 ~ 10/8 | luna |
| 이벤트 목록·상세 및 기간·진행 상태 관리 | 10/8 ~ 10/14 | luna |
| 이벤트 대상 건물·입주민 설정 기능 구현 | 10/14 ~ 10/18 | luna |
| 이벤트 알림·사용자 화면 연동 및 종료·취소 처리 | 10/18 ~ 10/23 | luna |
| V2 검색·인증·민원·이벤트 E2E 검증 및 배포 안정화 | 10/22 ~ 10/23 | russell, mark, luna |

## V3 — 서비스 확장 및 검색 고도화

> 구독·결제와 랭킹·광고 기능을 추가하고,
> 관리 인사이트와 검색 기능을 운영 환경 수준으로 고도화합니다.

| 이름 | 기간 | 담당자 |
| --- | --- | --- |
| 구독·결제 서비스 개발 및 토스 테스트 결제 API 연결 | 10/26 ~ 10/30 | russell |
| 구독 상품·결제 상태 및 이용 권한 관리 구현 | 10/26 ~ 10/28 | russell |
| 토스 결제 요청·검증 및 성공·실패 처리 | 10/28 ~ 10/30 | russell |
| 관리 인사이트 고도화| 11/1 ~ 11/4 | russell |
| 건물·기간별 관리 인사이트 조회 및 시각화 데이터 개선 | 11/1 ~ 11/4 | russell |
| Elasticsearch 기반 검색 기능 고도화 | 11/5 ~ 11/13 | russell |
| 민원·공지사항 Elasticsearch 인덱스 설계 및 데이터 색인 | 11/5 ~ 11/8 | russell |
| 형태소 분석·검색 관련도·필터·정렬·페이지네이션 적용 | 11/8 ~ 11/11 | russell |
| Elasticsearch 검색 성능 테스트 및 Fallback 처리 | 11/11 ~ 11/13 | russell |
| 랭킹 시스템 구현 | 10/26 ~ 11/3 | mark |
| 랭킹 점수 정책 및 기간·건물별 집계 기능 구현 | 10/26 ~ 10/30 | mark |
| 랭킹 조회·순위 변동·동점·초기화 처리 | 10/30 ~ 11/3 | mark |
| 광고 관리 및 노출 기능 구현 | 11/4 ~ 11/13 | mark |
| 광고 등록·수정·삭제 및 노출 기간·대상 설정 | 11/4 ~ 11/8 | mark |
| 광고 노출·클릭 집계 및 비활성·종료 광고 처리 | 11/8 ~ 11/13 | mark |
| V3 담당 기능 정의 및 개발 | 10/26 ~ 11/13 | luna |
| V3 서비스 확장 기능 E2E 검증 및 최종 배포 안정화 | 11/12 ~ 11/13 | russell, mark, luna |
