# 집사이(zipsAI)

### 프로젝트 기간: 2026.08.24 ~ <br>
### [서비스 바로가기](your-link)

<br>

##  목차
> - [프로젝트 소개](#프로젝트-소개)
> - [주요 기능](#주요-기능)
> - [팀원 소개](#팀원-소개)
> - [기술 스택](#기술-스택)
> - [개발 일정](#개발-일정)
> - [아키텍처 구조](#아키텍처-구조)
> - [API 명세서](#api-명세서)
> - [하위 위키 보기](#하위-위키-보기)

<br>

## 프로젝트 소개
- **이름**: 집사이(zipsAI)
- **목표**: 원룸·고시원 등 소형 주거시설의 민원·시설 관리 기록을 통합하고, AI를 활용해 민원 분류·우선순위 판단·반복 문제 및 이상 징후를 발견하여 관리 누락과 대응 지연을 줄이는 것

<br>

## 주요 기능
- **건물 및 입주민 관리**
  - 관리자의 건물 등록 및 관리
  - 입주민 초대 및 건물 가입
  - 건물별 입주민 관리

- **공지사항 관리**
  - 전체 또는 특정 세대 대상 공지 작성
  - 입주민 공지사항 조회

- **시설 민원 접수 및 관리**
  - 사진과 텍스트를 활용한 시설 문제 신고
  - 민원 상태 관리 및 처리 현황 조회
  - 접수 → 처리 중 → 완료 상태 관리

- **AI 기반 민원 분석**
  - 사진과 설명을 기반으로 문제 유형 자동 분류
  - 민원 긴급도 자동 판단
  - 민원 처리 우선순위 판단 지원

- **유사 민원 및 반복 문제 분석**
  - 동일 건물 내 유사 민원 자동 그룹화
  - 반복적으로 발생하는 시설 문제 파악
  - 공통 문제 가능성 분석

- **AI 생활정보 챗봇**
  - 건물 규칙 및 생활 정보 질의
  - 공지사항과 관리 매뉴얼을 기반으로 답변
  - RAG 기반 정보 검색 및 답변 제공

- **입주민 커뮤니티**
  - 건물 인증을 완료한 입주민 대상 커뮤니티 제공
  - 같은 건물 입주민 간 생활 정보 공유

<br>

## 팀원 소개

| 이름 | 역할 | 주요 업무 |
|------------------|----------------------|------------|
| max.lim | 인프라 | 인프라 및 배포 환경 구축 |
| russell.kang | 백엔드, 프론트엔드 | 백엔드 및 프론트엔드 개발 |
| luna.kim | 백엔드, 프론트엔드 | 백엔드 및 프론트엔드 개발 |
| mark.park | 백엔드, 프론트엔드 | 백엔드 및 프론트엔드 개발 |
| linda.hwang | AI | AI 기능 개발 및 AI 모델 연동 |
| kaia.baek | AI | AI 기능 개발 및 AI 모델 연동 |
<br>

## 기술 스택

| 분류 | 기술 |
|------|------|
| Frontend | Ex) React, TypeScript |
| Backend | Ex) Spring Boot |
| DevOps | Ex) GitHub Actions, Docker, Nginx, AWS |

<br>

## 개발 일정

| 기간 | 주요 작업 |
|------|-----------|
| MM/DD ~ MM/DD | 기획 |
| MM/DD ~ MM/DD | 디자인 |
| MM/DD ~ MM/DD | 개발 |
| MM/DD ~ MM/DD | 테스팅 및 배포 |

<br>

## 아키텍처 구조
> <img width="1774" height="700" alt="image" src="https://github.com/user-attachments/assets/96f296f3-6cd2-4bf4-983d-357441c83070" />


<img width="891" height="490" alt="image" src="https://github.com/user-attachments/assets/6310362a-d598-4719-921f-e4b88207bac0" />


<br>

## API 명세서
- [Google Sheet](https://docs.google.com/spreadsheets/d/1cH46jgYsVJIX3xnDq0lcsgSERN3DW_JDxrSUiAB3urA/edit?usp=sharing)

<br>

## 하위 위키 보기
- [Frontend Wiki 바로가기](https://github.com/100-hours-a-week/KTB4-19th-BE/wiki/Frontend-Wiki)
- [Backend Wiki 바로가기](https://github.com/100-hours-a-week/KTB4-19th-BE/wiki/Backend-Wiki)
