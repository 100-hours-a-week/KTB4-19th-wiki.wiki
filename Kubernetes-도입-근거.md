# Kubernetes 도입 근거

> 이 문서는 V3에서 서비스·조직 성장에 따라 Kubernetes를 운영 플랫폼으로 도입하는 근거를 정리한다.

## 결정: V3에서는 Kubernetes 기반 운영 플랫폼을 도입한다

V3에서는 서비스가 전국으로 확장되고, 입주민·관리자 기능, 실시간 연결, 비동기 작업이 독립 Application과 Repository로 분리된다. 각 팀은 개발·스테이징·운영 환경에서 자신의 Application을 독립적으로 배포하고 운영해야 한다.

또한 사용자 API, SSE 연결, 민원 AI 분석, 일일 인사이트 배치는 서로 다른 트래픽·자원·실행 시간 특성을 가진다. V3에서는 여러 Application과 환경의 배포, 접근 권한, 설정, Resource를 공통 기준으로 관리하기 위해 Kubernetes를 운영 플랫폼으로 도입한다.


## 1. V3의 팀·Application·배포 단위

V2에서는 API Backend와 Document Worker를 중심으로 운영했다. V3에서는 기능의 사용 흐름과 실행 특성에 따라 Application을 나누고, 각 팀이 자신의 Application을 독립적으로 배포한다.

| 담당 조직 | 독립 Application과 Repository | 운영 책임 |
| --- | --- | --- |
| 입주민 서비스 팀 | 입주민 API<br>`resident-api` | AI 질의, 민원 접수, 내 민원 상태 확인. 저녁·전국 사건 피크에 맞춰 확장 |
| 건물 운영 팀 | 관리자 운영 API, SSE Connection Application, Worker<br>`manager-api`, `sse-connection`, `operation-worker` | 관리자 조회·민원 처리, 실시간 이벤트, 민원 AI 분석·일일 인사이트·문서 색인 |
| AI 팀 | AI Service | 모델, AI API, RunPod 실행 환경 |
| Platform 운영 팀 | 인프라 Repository | Kubernetes 환경, 공통 배포 기준, 접근 권한, 로그·관측 기준 |

SSE와 Worker는 별도 팀이 아니라 건물 운영 팀이 소유하는 독립 Application이다. 인증도 독립 Service로 분리하지 않고, 각 Application이 공통 인증 모듈과 동일한 토큰 규칙을 사용한다.

각 Application Repository에는 코드, Dockerfile, Helm Chart, 환경별 Values를 함께 둔다. `develop` 브랜치는 개발 환경, `staging` 브랜치는 스테이징 환경, `main` 브랜치는 운영 환경과 연결한다.

| 브랜치 | 연결 환경 | 적용 설정 |
| --- | --- | --- |
| `develop` | 개발 | 개발용 Values와 Secret 참조 |
| `staging` | 스테이징 | 스테이징용 Values와 Secret 참조 |
| `main` | 운영 | 운영용 Values와 Secret 참조 |

CI는 해당 브랜치의 코드를 이미지로 만들고, Argo CD는 그 브랜치의 Helm 설정을 연결된 환경에 동기화한다. 따라서 개발·스테이징·운영은 같은 배포 구조를 사용하면서도 환경별 설정과 이미지 버전을 독립적으로 관리한다.

## 2. ECS로도 운영할 수 있는데, 왜 Kubernetes를 선택하는가?

V3에서는 여러 팀이 API, SSE, Worker, 정기 배치를 독립적으로 운영한다. ECS도 각 실행 단위를 나누고 환경별 설정과 배포 절차를 구성할 수 있다.

| 운영 항목 | ECS 유지·개선 | V3의 Kubernetes 운영 방식 |
| --- | --- | --- |
| 실행 단위 | API·SSE는 ECS Service, 일회성 작업은 Run Task, 정기 작업은 EventBridge로 구성 | API·SSE는 Deployment, Worker는 Deployment 또는 Job, 정기 작업은 CronJob으로 정의 |
| 환경별 설정 | Task Definition, AWS Secret, Pipeline 설정을 환경별로 조합 | Helm Chart는 공통으로 두고 환경별 Values만 분리 |
| 접근·자원 관리 | IAM, Task CPU·Memory, Auto Scaling 정책을 Service별로 구성 | Namespace·RBAC, Resource 설정, Workload 정책을 공통 방식으로 적용 |
| 배포 반영 | CI/CD Pipeline이 AWS 리소스를 직접 변경 | Argo CD가 환경별 브랜치의 선언 상태를 동기화 |

표처럼 ECS에서도 V3의 각 요구사항을 구현할 수 있다. 하지만 V3에서는 단순히 기능을 구현하는 것을 넘어, 모든 Application에 아래 운영 기준을 공통으로 적용해야 한다.

### V3에서 반드시 보장해야 하는 운영 기준

- 팀은 자신이 담당하는 Application과 환경에만 접근·배포할 수 있어야 한다.
- Worker·배치 작업이 자원을 과도하게 사용해도 API·SSE 서비스에 영향을 주지 않아야 한다.
- 모든 Application은 Resource 설정, 상태 확인, 로그 식별 정보, 배포 기준을 공통으로 가져야 한다.
- 운영 정책과 배포 변경은 Git PR로 검토되고, 승인된 설정만 운영 환경에 반영되어야 한다.

ECS에서는 이 기준을 위해 ECS Service, Task, EventBridge, IAM, Pipeline 등 여러 AWS 서비스와 별도 자동화를 조합해 팀별 운영 방식을 만들어야 한다.

V3에서는 이를 개별 자동화에 맡기지 않는다. Kubernetes의 Namespace·RBAC으로 팀과 환경의 접근 경계를 나누고, Resource 설정과 Workload 정책으로 실행 단위별 자원 사용을 관리한다. Helm은 같은 Application의 배포 구조를 재사용하고 환경별 값만 분리하며, GitOps는 Git에서 검토된 배포 설정을 Argo CD가 반영하도록 만든다.

> **결정**
>
> ECS도 위 요구사항을 구현할 수 있다. 그러나 V3에서는 여러 팀·Application·환경의 운영 정책을 개별 AWS 설정과 자동화로 관리하지 않고, 클러스터 공통 규칙으로 적용하기 위해 Kubernetes를 도입한다.
