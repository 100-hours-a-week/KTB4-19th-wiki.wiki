# zipsAI Backend Wiki

### [서비스 바로가기](https://zips-ai.com)
[Backend Repository](https://github.com/100-hours-a-week/zipsAI-Backend)

<br />

## 목차
> - [개발 일정](#개발-일정)
> - [컨벤션 룰](#컨벤션-룰)
> - [트러블 슈팅](#트러블-슈팅)
> - [ERD](#ERD)
> - [API](#API)
> - [배포 환경 및 CI/CD 파이프라인](#배포-환경-및-CICD-파이프라인)
> - [코드 품질 관리 도구](#코드-품질-관리-도구)

<br />

## 개발 일정
| 기간 | 주요 작업 |
|------|-------------|
| 1개월 차 (1~4주) | **통합 관리 DB 및 민원 접수/조회 API MVP 구축**<br>• 건물/시설물/세입자/관리자 도메인 ERD 설계 및 기본 CRUD API 구현<br>• 시설 점검·민원·작업 이력 통합 관리 DB 구조화 및 인증/인가(JWT) 시스템 구축 |
| 2개월 차 (5~8주) | **AI 민원 자동 분류·요약 및 우선순위 파이프라인 구축**<br>• LLM API(OpenAI/FastAPI) 연동을 통한 민원 텍스트 자동 요약 및 카테고리 분류 백엔드 로직 구현<br>• 민원 긴급도 및 우선순위 자동 산정 알고리즘 적용 |
| 3개월 차 (9~12주) | **반복 이상 징후 분석 및 리포트/가이드 엔진 구현**<br>• 과거 이력 기반 반복 시설 문제 패턴 감지 알고리즘 및 관리자 알림 파이프라인 구축<br>• 표준 조치 가이드 추천 API 제공 및 통합 E2E 테스트/최종 배포 |

<br />

## 컨벤션 룰

### 1. 코드 스타일 가이드
1. EditorConfig 설정

설정 항목 | 값 | 설명
-- | -- | --
charset | utf-8 | 인코딩 설정
end_of_line | lf | 개행 문자 설정 (Linux/Mac 표준)
indent_style | space | 들여쓰기 방식
indent_size | 4 | 들여쓰기 크기
insert_final_newline | true | 파일 끝에 빈 줄 추가
trim_trailing_whitespace | true | 라인 끝 불필요한 공백 제거
max_line_length | 120 | 최대 라인 길이 제한

### 2. CheckStyle 설정

항목 | 규칙
-- | --
클래스명 | PascalCase (예: `IssueService`)
변수명 및 메서드명 | camelCase (예: `findIssueById`)
상수명 | UPPER_SNAKE_CASE (예: `MAX_RETRY_COUNT`)
패키지명 | 소문자 연속 사용 (예: `com.zipsai.domain.issue`)
탭 사용 | 허용
줄 바꿈 | 클래스, 메서드 선언 및 로직 단락 구분 시 빈 줄 1줄 사용
최대 라인 길이 | 120자
제어문 블록 {} | K&R 스타일 (선언부와 같은 줄에 `{` 시작)
연산자 배치 | 연산자 뒤에 공백 배치 (예: `a + b`)
import 순서 | java -> javax -> org -> com 순으로 정렬 및 와일드카드(`*`) 사용 금지
주석 스타일 | Javadoc 스타일(`/** ... */`) 또는 라인 주석(`//`) 사용

### 3. 커밋 메시지 컨벤션

** 커밋 메시지는 type: message 형식을 따르며, 아래의 규칙을 따릅니다. **  

**제목 규칙**

- 제목은 다음 대소문자 스타일 중 하나를 따라야 합니다:
    - sentence-case
    - start-case
    - pascal-case
    - upper-case
    - lower-case
- 제목 끝에 마침표(.)를 사용하지 않습니다.
- 제목은 최소 5자 이상이어야 합니다.
- 전체 헤더는 72자를 초과하지 않아야 합니다.

타입 | 설명
-- | --
build | 빌드 시스템 또는 외부 의존성 관련 변경
chore | 기타 자잘한 작업 (설정 파일 변경, 패키지 설치 등)
content | 콘텐츠 및 데이터 관련 파일 수정
docs | 문서 수정 (README, Wiki 등)
feat | 새로운 기능 추가
fix | 버그 수정
refactor | 코드 리팩토링 (기능 변화 없음)
style | 코드 포맷팅, 세미콜론 누락 등 (코드 의미 변경 없음)
test | 테스트 코드 추가 및 수정
deploy | 배포 관련 작업 및 스크립트 수정

#### 커밋 메시지 형식
<pre><code>type: 제목 (#이슈번호)

본문 (선택 사항)

</code></pre>

예시
<pre><code>feat: AI 민원 자동 요약 API 연동 (#42)

OpenAI API를 활용하여 접수된 민원 텍스트를 자동 요약하고 DB에 저장하는 로직 구현

</code></pre>

### 4. 추가 규칙
<ul>
<li>PR 제목은 커밋 메시지와 동일한 형식을 유지합니다.</li>
<li>한 번의 PR은 하나의 목적을 가져야 합니다.</li>
<li>코드 리뷰를 거친 후 최소 1명 이상의 승인(Approve)을 받아 병합을 수행합니다.</li>
</ul>
<p>이 컨벤션을 준수하여 팀의 코드 품질을 유지하고 원활한 협업을 진행합시다!</p>

<br />

## 트러블 슈팅
- [1. LLM 비동기 호출 처리 시 타임아웃 및 스레드 병목 해결](https://github.com/100-hours-a-week/zipsAI-Backend/issues/1)

<br />

## ERD
> ERD 도메인 모델링 링크: [zipsAI ERD Diagram (erdcloud)](https://www.erdcloud.com/d/wTuouLBimEmBRJwdJ)

<br />

## API
1. [API 인증 흐름 (JWT 기반 Authentication)](https://github.com/100-hours-a-week/zipsAI-Backend/wiki/API-Auth)
2. [API 공통 응답 규격 (ApiResponse Format)](https://github.com/100-hours-a-week/zipsAI-Backend/wiki/API-Response-Format)
3. [에러 메시지 및 예외 코드 목록](https://github.com/100-hours-a-week/zipsAI-Backend/wiki/Error-Codes)

<br />

## 배포 환경 및 CI/CD 파이프라인
> GitHub Actions를 활용하여 `dev` 및 `main` 브랜치에 Push 발생 시 Docker 이미지 빌드 후 AWS EC2 (또는 NCP) 인스턴스로 자동 배포됩니다.

<br />

## 코드 품질 관리 도구

| 도구 | 역할 | 목적 |
|------|-------------|-------------|
| .editorconfig | 들여쓰기 및 인코딩 통일 | IDE에 상관없이 동일한 개발 환경 유지 |
| Checkstyle | Java 정적 코드 분석 | 코드 스타일 컨벤션 준수 검사 |
| JaCoCo | 코드 커버리지 측정 | 테스트 코드 작성 비율 모니터링 (목표 커버리지: 70%) |
| Java Test Fixtures | 테스트 데이터 생성 유틸 | 반복적인 테스트 객체 생성 로직 모듈화 |
| SonarQube | 코드 품질 및 보안 취약점 분석 | 코드 중복, 버그, 보안 취약점 사전 감지 |