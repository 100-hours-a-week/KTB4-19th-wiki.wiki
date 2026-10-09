# Kubernetes 도입 및 운영 방식 결정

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

## 3. Kubernetes를 어떤 방식으로 운영할 것인가?

Kubernetes 도입을 결정했으므로, 이제 Control Plane까지 직접 운영할지 AWS Managed Kubernetes인 EKS를 사용할지 판단한다. 이 선택은 Application의 Kubernetes 사용 방식보다, Cluster 자체의 장애·Upgrade·핵심 Add-on을 누가 책임지는지를 결정한다.

> **결정**
>
> V3의 Kubernetes 운영 방식으로 **EKS**를 선택한다.
>
> AWS 환경에서 Control Plane 운영 부담을 줄이고, Platform 팀이 Application 배포·권한·자원 관리에 집중하기 위해서다.

### 비교에 사용하는 현재 조건

| 항목 | V3 조건 | 이번 판단에서의 의미 |
| --- | --- | --- |
| 서비스 환경 | AWS VPC, IAM, Load Balancer, Storage를 계속 사용 | AWS 서비스와의 연동을 직접 구성할지, EKS의 관리형 연동을 활용할지 비교 |
| 운영 대상 | API, SSE, Worker, 정기 배치와 개발·스테이징·운영 환경 | Platform 팀은 여러 Application의 배포·권한·Node·자원 기준을 먼저 운영해야 함 |
| 팀 구조 | 도메인 팀과 Platform 운영 역할이 분리 | kubeadm을 선택하면 기존 Platform 역할에 Control Plane·etcd·Upgrade 운영까지 추가됨 |
| 예산 | 월 80만 원 | Cluster 비용뿐 아니라 Node·Storage·네트워크 비용을 함께 고려 |

### kubeadm과 EKS 비교

| 비교 항목 | kubeadm 직접 운영 | EKS |
| --- | --- | --- |
| Control Plane | API Server, Scheduler, Controller Manager, etcd를 직접 설치·고가용성 구성·복구 | AWS가 Control Plane의 가용성과 비정상 노드 교체를 관리 |
| Upgrade·보안 패치 | Kubernetes 버전, 인증서, Control Plane 보안 패치를 직접 검증·적용 | EKS 지원 버전과 절차에 맞춰 Cluster Upgrade 수행 |
| Worker Node | Node 생성·교체·패치·확장까지 직접 구성 | Node 운영은 여전히 필요하지만 Managed Node Group 등 AWS 관리 기능 활용 가능 |
| CNI·핵심 Add-on | CNI, CoreDNS, kube-proxy, CSI Driver를 선택·설치·Upgrade·장애 대응 | Amazon VPC CNI, CoreDNS, kube-proxy 등 EKS Add-on을 통해 설치·업데이트 관리 가능 |
| AWS 연동 | IAM, Load Balancer Controller, EBS·EFS CSI Driver 연동을 직접 구성 | AWS IAM·VPC·Load Balancer·Storage 연동에 맞는 관리형 구성 활용 가능 |
| 비용 | EKS Cluster 사용료는 없지만 Control Plane EC2·etcd Storage·백업 비용과 운영 부담 발생 | Standard 지원 기준 Cluster당 시간당 0.10 USD가 추가되며, Node·Storage·네트워크 비용은 별도 발생 |
| Platform 팀의 책임 | Application 운영 기준과 함께 Control Plane 장애·백업·복구까지 담당 | Application·Node·권한·배포 기준에 집중하고 Control Plane은 AWS가 담당 |
| 제어 범위 | API Server·etcd·CNI 등 Cluster 내부 구성을 직접 제어 | Application 리소스는 자유롭게 운영하고, Control Plane 내부 구성은 AWS 관리 범위 안에서 사용 |

직접 운영에서 얻는 제어 범위는 API Server 옵션, etcd 구성·백업 방식, 핵심 네트워크 구성처럼 Kubernetes 자체를 조정하는 자유다. 반면 Deployment, Service, Namespace, RBAC, Helm, Argo CD, HPA처럼 V3에서 실제로 설계할 Application 운영 방식은 EKS에서도 동일하게 사용할 수 있다. V3에는 Control Plane 내부를 별도로 변경해야 하는 요구사항이 없으므로, 이 제어 범위보다 관리 부담을 줄이는 쪽을 선택한다.

### EKS 사용료는 무엇과 비교해야 하는가?

kubeadm에는 EKS Cluster 사용료가 없지만, 운영 환경에서 Control Plane을 한 대만 두는 것은 비교 대상이 될 수 없다. 한 대가 장애 나면 새 Pod 배포·확장·복구가 불가능해지기 때문이다.

일반적인 kubeadm의 stacked etcd 구성에서는 Control Plane Node마다 etcd도 함께 실행한다. 따라서 한 Node 장애에도 etcd quorum을 유지하려면 여러 AZ에 Control Plane Node 3대를 둔다. 별도 etcd 구성 방식을 선택할 수도 있지만, 이 경우에도 etcd는 3대 이상으로 고가용성을 구성해야 한다.

kubeadm Control Plane의 공식 최소 조건은 2 vCPU와 2 GiB RAM이다. `t3.small`이 이 조건에는 맞지만 여유가 없으므로, 이번 비교에서는 서울 리전 `t3.medium` 3대를 고가용성 Control Plane의 최소 비교 기준으로 사용한다.

```text
kubeadm 직접 운영
- t3.medium Control Plane EC2 3대: 월 약 114 USD
- Kubernetes API용 Load Balancer
- Control Plane Storage·백업·복구
- Upgrade·인증서·Add-on 장애 대응

EKS
- 월 약 72 USD의 Control Plane 사용료 (30일 기준 Cluster 1개)
- AWS가 여러 AZ의 Control Plane 고가용성과 비정상 구성요소 교체를 관리
- 우리 팀은 Worker Node와 Application 운영에 집중
```

`t3.medium` 3대의 약 114 USD는 EC2 비용만 계산한 값이다. 따라서 EKS의 월 사용료는 단순히 추가되는 비용이 아니라, 고가용성 Control Plane을 직접 구성·운영하는 비용과 책임을 AWS에 위임하는 비용이다. Worker Node, Storage, Load Balancer, 네트워크 비용은 두 방식 모두 별도로 발생한다.

### 현재 V3 서비스에 대한 판단

kubeadm은 Control Plane 구성과 CNI를 세밀하게 직접 제어해야 하거나, Control Plane 자체를 운영할 전담 역량을 확보한 경우에 적합하다. 반면 현재 V3의 Platform 운영 역할은 여러 팀의 배포, 권한, Node, Workload 기준을 정립하는 데 집중해야 한다.

V3에서는 이미 Kubernetes 도입으로 새로운 운영 복잡성을 받아들인다. 이 상태에서 Control Plane 고가용성, etcd 백업·복구, 인증서·Upgrade, 핵심 Add-on 장애까지 직접 운영하면 Platform 팀의 책임 범위가 과도하게 넓어진다. AWS 환경을 계속 사용하고 월 80만 원 예산 안에서 운영해야 한다는 조건도 EKS에 더 적합하다.
