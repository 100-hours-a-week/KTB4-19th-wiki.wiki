# Kubernetes 도입 근거

> 이 문서는 V3에서 서비스·조직 성장에 따라 Kubernetes를 운영 플랫폼으로 도입하는 근거를 정리한다.
> EKS·kubeadm 등 Kubernetes 운영 방식과 구체적인 Architecture는 다음 설계에서 결정한다.

## 결정: V3에서는 Kubernetes 기반 운영 플랫폼을 도입한다

V3에서는 서비스가 전국으로 확장되고, 입주민·관리자 기능, 실시간 연결, 비동기 작업이 독립 Application과 Repository로 분리된다. 각 팀은 개발·스테이징·운영 환경에서 자신의 Application을 독립적으로 배포하고 운영해야 한다.

또한 사용자 API, SSE 연결, 민원 AI 분석, 일일 인사이트 배치는 서로 다른 트래픽·자원·실행 시간 특성을 가진다. V3에서는 여러 Application과 환경의 배포, 접근 권한, 설정, Resource를 공통 기준으로 관리하기 위해 Kubernetes를 운영 플랫폼으로 도입한다.


## 1. V2와 V3의 조직·Application 운영 단위는 어떻게 달라졌는가?

앞 문서에서는 V3의 사용자 API 트래픽, AI 작업, SSE 연결과 일일 인사이트 배치가 서로 다른 시간대와 방식으로 자원을 사용한다는 점을 확인했다.

V2에서는 API Backend와 Document Worker를 중심으로 운영하고, AI 모델·RunPod 운영은 AI 팀이 담당했다. V3에서는 서비스가 전국으로 확장되고 기능과 담당 조직이 늘어나면서, 하나의 Backend 중심 운영 방식만으로는 팀별 변경과 배포를 조율하기 어려워진다.

| 구분 | V2 | V3 | 운영상 변화 |
| --- | --- | --- | --- |
| 담당 조직 | Backend 팀이 API·Worker를 개발하고, Cloud 팀이 전체 배포를 담당하며, AI 팀이 AI 모델·RunPod을 담당 | 입주민 서비스, 건물 운영, AI, Platform 운영의 책임이 분리 | 팀마다 변경 범위와 배포 주기가 달라짐 |
| Application 단위 | API Backend와 Document Worker 중심 | 입주민 API, 관리자 운영 API, SSE 연결, 민원 AI 분석·인사이트 Worker, 문서 색인 Worker | 기능별 독립 배포·확장 요구사항이 생김 |
| Repository | 비교적 적은 Repository와 공통 배포 흐름 | Application별 독립 Repository와 Pipeline 운영 | 한 팀의 변경이 다른 기능의 배포를 막지 않아야 함 |
| 운영 환경 | 개발·운영 환경 중심 | 개발·스테이징·운영 환경 분리 | 운영 반영 전 부하·마이그레이션·배포 리허설이 필요 |
| 확장 기준 | API 요청과 Document Worker 작업량 중심 | 입주민 피크 요청, 관리자 조회, SSE 연결 수, 민원 AI 분석, 인사이트 배치 작업량별로 다름 | Service별 Resource·Replica·Autoscaling 기준이 필요 |

### V3에서 각 조직은 무엇을 담당하는가?

V3의 조직 분리는 기술 하나마다 별도 팀을 만드는 것이 아니라, 사용자와 업무 도메인을 기준으로 책임을 나눈다. SSE나 Worker는 별도 팀이 아니라, 해당 업무를 담당하는 팀이 운영하는 독립 Application이다.

| 조직 | 담당 범위 | 주요 Application | 담당 Repository |
| --- | --- | --- |
| 입주민 서비스 팀 | 입주민의 AI 질의, 민원 접수, 내 민원 상태 확인 기능 | 입주민 API | `resident-api` |
| 건물 운영 팀 | 관리자 홈, 민원 조회·처리, 실시간 상태 전달, 민원 분석·인사이트 기능 | 관리자 운영 API, SSE Connection Application, Worker | `manager-api`, `sse-connection`, `operation-worker` |
| AI 팀 | 모델, AI API, RunPod 실행 환경 | AI Service | AI Service Repository |
| Platform 운영 팀 | 공통 실행 환경, 배포 기준, 접근 권한, 관측 기준 | 개발·스테이징·운영 환경과 공통 운영 도구 | 인프라 Repository |

AI 팀은 모델과 RunPod 운영을 계속 담당한다. 따라서 V3에서 Cloud·Platform 운영 범위가 AI 모델 인프라까지 확장되는 것은 아니다. 대신 여러 Application이 AI Service를 안정적으로 호출하고, 환경별 설정과 배포·장애 대응을 일관되게 관리하는 문제가 중요해진다.

각 도메인 팀은 자신이 담당하는 Application Repository에서 코드, Dockerfile, Helm Chart, 환경별 Values를 함께 관리한다. Helm Chart는 해당 Application을 Kubernetes에서 어떻게 실행할지 정의하는 공통 배포 구조이고, Values에는 개발·스테이징·운영 환경에서 달라지는 설정을 둔다.

각 Application Repository의 `develop` 브랜치는 개발 환경, `staging` 브랜치는 스테이징 환경, `main` 브랜치는 운영 환경과 연결한다. Argo CD는 환경별로 연결된 브랜치를 감시하여 해당 환경에만 배포한다. 따라서 별도 GitOps Repository 없이도 코드 변경과 환경별 배포 설정을 한 Repository에서 함께 관리할 수 있다.

### V3의 서비스 분리와 운영 단위

앞에서 정의한 변화에 따라 V3에서는 하나의 Backend를 기능별로 나누는 수준을 넘어, 각 팀이 자신의 서비스 변경을 독립적으로 배포할 수 있는 MSA 구조로 전환한다.

| Service | 책임 | 분리하는 이유 |
| --- | --- | --- |
| 입주민 Service | AI 질의, 민원 접수, 내 민원 상태 조회 | 저녁·전국 사건 때 요청이 집중되는 사용자 흐름을 독립적으로 확장·배포해야 함 |
| 관리자 운영 Service | 관리자 조회, 민원 처리, AI 인사이트 확인 | 입주민 피크와 다른 조회 중심 사용 패턴과 배포 주기를 가짐 |
| SSE Connection Application | 로그인 사용자의 연결 유지와 민원 상태 이벤트 전달 | HTTP 요청 처리와 달리 동시 연결 수와 재연결 상황을 기준으로 운영해야 함 |
| Worker Application | 민원 AI 분석, 일일 인사이트, 문서 색인 | 즉시 처리와 배치 작업을 API와 분리하여 우선순위·장애 범위를 관리해야 함 |

여기서 SSE와 Worker는 새로운 팀을 뜻하지 않는다. 각 도메인 팀이 소유하되, 실행 특성이 다른 Application으로 분리한다. 인증은 독립 Service로 분리하지 않고, 각 Application이 공통 인증 모듈과 동일한 토큰 규칙을 사용한다.

앞 문서에서 정리한 트래픽 변화와 운영 부하를 이 구조의 확장 기준으로 사용한다. 따라서 Service마다 같은 수의 Container를 늘리는 대신, 입주민 API는 요청 피크, 관리자 운영 API는 조회 부하, SSE는 연결 수, Worker는 대기 작업량을 각각 기준으로 Resource와 확장 정책을 정한다. 세부 수치와 정책은 Kubernetes Architecture 설계에서 결정한다.

## 2. 개발·스테이징·운영 환경이 늘면서 관리 대상이 증가한다

V2에서는 비교적 적은 Application을 개발·운영 환경 중심으로 관리했다. V3에서는 여러 Service를 독립 배포하고 운영 반영 전 k6 부하 테스트, 데이터베이스 마이그레이션, Service 간 연동, 배포·Rollback 리허설을 검증하기 위해 스테이징 환경을 추가한다.

이 변화의 핵심은 환경의 역할 자체가 아니라 관리 대상의 증가다. Service와 환경의 조합만큼 이미지 버전, 외부 연결 주소, 데이터베이스·메시지 큐 설정, AI 연결 정보, Secret, 배포 이력과 접근 권한이 늘어난다.

따라서 V3에서는 설정을 코드와 분리하고, 어떤 Service가 어느 환경에 어떤 설정과 버전으로 배포되었는지 일관되게 관리할 운영 방식이 필요하다.

## 3. 팀별 운영 책임과 배포 기준을 정립한다

V3의 목표는 모든 팀이 인프라를 직접 운영하는 것이 아니다. 도메인 팀은 자신이 소유한 Service의 변경과 운영 요구사항을 책임지고, Platform 운영 팀은 여러 팀이 같은 기준으로 배포·운영할 수 있는 공통 환경을 제공한다.

| 구분 | 책임 |
| --- | --- |
| 도메인 팀 | Service 코드·이미지, Resource 요구사항, 확장 기준, 장애 시 Service 관점의 대응 |
| AI 팀 | 모델·AI API·RunPod 운영 및 AI 응답 품질·용량 관리 |
| Platform 운영 팀 | 환경 구성, 공통 배포 기준, 접근 권한, 관측·감사 기준, 클러스터 운영 |

이 구조에서는 팀마다 다른 방식으로 배포하고 권한을 부여할 수 없다. Service·환경·팀이 늘어도 동일하게 적용할 수 있도록 배포 형식, 환경 설정과 Secret 관리, 접근 권한, 변경 이력과 Rollback 기준을 운영 표준으로 정립해야 한다. 구체적인 도구와 적용 방식은 운영 플랫폼을 선택한 뒤 설계한다.

## 4. ECS로도 운영할 수 있는데, 왜 Kubernetes를 선택하는가?

V3에서는 입주민 API, 관리자 운영 API, SSE, Worker처럼 실행 특성이 다른 Application을 여러 팀이 독립적으로 배포한다. 개발·스테이징·운영 환경까지 분리되면서, 각 Application의 자원, 접근 권한, 설정, 로그, 배포 이력을 같은 기준으로 관리해야 한다.

Kubernetes는 API, 실시간 연결, 비동기 Worker, 정기 배치 작업을 하나의 리소스 모델 안에서 정의할 수 있다. Platform 운영 팀은 이 모델에 Resource, 상태 확인, 권한, 로그 메타데이터 같은 공통 기준을 제공하고, 각 팀은 자신의 Application을 독립적으로 운영한다.

| 운영 항목 | ECS 유지·개선 | V3의 Kubernetes 운영 방식 |
| --- | --- | --- |
| 실행 단위 | API·SSE는 ECS Service로 실행하고, 일회성 작업은 Run Task, 정기 작업은 EventBridge로 실행 | API·SSE는 Deployment, Worker는 Deployment 또는 Job, 정기 작업은 CronJob으로 같은 Kubernetes 설정 안에서 정의 |
| 환경별 설정 | Task Definition과 AWS Secret·설정을 환경별 Pipeline에서 조합 | 같은 Repository의 Helm Chart를 사용하고, 환경별 브랜치에서 해당 Values를 적용 |
| 배포 이력과 반영 | CI/CD Pipeline이 AWS 리소스를 직접 변경 | CI가 이미지를 만들고, Argo CD가 환경별 브랜치의 배포 설정을 해당 환경에 동기화 |

ECS로도 위 요구사항을 구현할 수 있다. V3에서 Kubernetes를 선택하는 이유는 각 AWS 서비스를 조합해 팀별 운영 방식을 만들기보다, 여러 팀·Service·환경에 동일한 운영 규칙을 제공하는 플랫폼을 만들기 위해서다.

> **결정**
>
> V3에서는 ECS를 기술적으로 사용할 수 없어서가 아니라, 여러 팀·Service·환경에 공통 운영 기준을 제공하기 위해 Kubernetes를 도입한다.
>
> 각 팀은 자신의 Application을 독립적으로 배포·확장하되, Resource·상태 확인·권한·관측·배포 이력은 같은 기준으로 관리한다.