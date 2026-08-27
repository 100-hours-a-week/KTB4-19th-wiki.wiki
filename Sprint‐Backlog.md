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