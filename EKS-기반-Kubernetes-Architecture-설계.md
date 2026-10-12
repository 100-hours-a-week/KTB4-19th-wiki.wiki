# EKS 기반 Kubernetes Architecture 설계

앞 문서에서는 V3의 서비스·조직 성장에 따라 Kubernetes를 운영 플랫폼으로 도입하고, Control Plane 운영 부담을 줄이기 위해 EKS를 선택하였다.

이 문서에서는 V2 구조에서 유지할 구성요소와 EKS로 이전할 실행 영역을 먼저 구분한다. 이후 개발·스테이징·운영 환경의 분리 범위를 정하고, 그 위에 EKS Cluster·네트워크·Application 구조를 순서대로 설계한다.

## 1. 전체 인프라·환경 구조

V3의 목표는 V2의 AWS 기반 구성요소를 모두 Kubernetes 안으로 옮기는 것이 아니다. 데이터와 외부 서비스는 기존 AWS·외부 환경에 유지하고, ECS Fargate에서 실행하던 Application 영역만 EKS로 전환한다.

### V2 구성요소와 EKS 이전 범위

| 구분 | V3 방향 |
| --- | --- |
| VPC | 기존 V2 VPC를 재사용한다. `/16` CIDR을 사용하므로 EKS Node와 Pod를 수용할 IP 공간은 충분하다고 본다. |
| MySQL | Kubernetes Pod로 이전하지 않고 기존 Cluster 밖의 데이터 계층으로 유지한다. 이미 구축한 MySQL 운영 구조를 EKS 안으로 다시 옮겨 복제·백업·복구 책임을 늘리지 않는다. |
| 상태·메시지·파일 | Valkey, SQS, S3는 Cluster 밖의 AWS 구성요소로 유지한다. |
| AI | AI Service와 RunPod 실행 환경은 AI 팀의 외부 서비스로 유지한다. EKS Application은 이를 호출한다. |
| Frontend | S3 기반 정적 Frontend 제공 방식을 유지한다. |
| Application 실행 | ECS Fargate의 API·Document Worker 실행 영역을 EKS의 `resident-api`, `manager-api`, `sse-connection`, `operation-worker`, 정기 작업으로 전환한다. |

EKS는 여러 Application을 독립적으로 배포·확장·운영하는 실행 플랫폼 역할을 맡는다. MySQL의 복제·백업·복구 방식은 이후 데이터 계층 설계에서 계속 관리한다.

### 개발·스테이징·운영 환경 분리 범위

V3 초기에는 EKS Cluster를 환경마다 분리하지 않는다. 하나의 EKS Cluster 안에서 `dev`, `staging`, `prod` Namespace로 환경을 구분한다.

| 구분 | 결정 | 이유 |
| --- | --- | --- |
| VPC | 하나의 기존 V2 VPC를 공유 | 기존 데이터·메시지 구성요소와의 네트워크 경로를 유지하고, 별도 VPC 연결과 NAT·라우팅 운영을 늘리지 않는다. |
| EKS Cluster | 하나 | 초기 Kubernetes 도입 단계에서 Control Plane, Add-on, Node, 관측 대상을 불필요하게 늘리지 않는다. |
| 환경 | `dev`·`staging`·`prod` Namespace 분리 | 환경별 리소스 이름·접근 권한·배포 대상을 논리적으로 구분한다. 세부 RBAC·ResourceQuota·NetworkPolicy는 이후 설계한다. |

> **결정**
>
> V3 초기에는 기존 V2 VPC 안에 EKS Cluster 하나를 구성하고, `dev`·`staging`·`prod` Namespace로 환경을 분리한다.
>
> 여러 Cluster의 Control Plane·Add-on·Node를 운영하는 부담보다, 하나의 Cluster 안에서 공통 운영 기준을 빠르게 정립하는 것을 우선한다.

### Cluster 분리 재검토 기준

Namespace, RBAC, ResourceQuota, 전용 Node Group으로 환경 간 영향을 충분히 제한할 수 있다. 다만 Cluster 자체의 변경은 모든 Namespace가 공유한다.

다음 상황에서는 `prod Cluster`와 `non-prod Cluster` 분리를 재검토한다.

- Kubernetes 버전, CNI·CoreDNS 등 Add-on, Node Group 변경을 운영 적용 전에 독립 Cluster에서 반복 검증해야 하는 경우
- 개발·스테이징 부하가 환경별 정책과 전용 Node Group만으로도 운영에 영향을 주는 경우
- 운영 환경에 더 강한 접근 격리와 변경 승인 절차가 요구되는 경우
- 추가 Cluster의 비용과 운영 부담을 감당할 Platform 운영 역량이 확보된 경우

## 2. EKS Cluster·네트워크 기반 구조

V2에서는 비용과 운영 범위를 고려해 AZ 전체 중단을 수용하였다. V3에서는 전국 서비스의 민원·AI·SSE 흐름이 하나의 AZ 장애로 모두 멈추지 않도록, 계속 처리해야 하는 실행·통신 경로를 두 AZ에 분산한다.

### 멀티 AZ 구성 대상과 장애 대응

| 구성요소 | 단일 AZ 장애 시 피해 | 멀티 AZ 대응 |
| --- | --- | --- |
| ALB | 연결된 Target Pod가 한 AZ에만 있으면 해당 AZ 장애 시 사용자 HTTPS 요청 전체 실패 | ALB 하나를 두 AZ의 Public Subnet에 연결해 정상 Pod로 요청 전달 |
| EKS Worker Node | 같은 AZ의 API·SSE·Worker Pod가 함께 중단 | 두 AZ의 Private Subnet에 분산 |
| API·SSE Pod | 민원·조회와 실시간 상태 전달이 모두 중단 | 두 AZ의 Node에 분산해 남은 AZ에서 계속 처리 |
| NAT Gateway | RunPod 등 외부 AI 호출이 모두 중단 | 각 AZ의 Public Subnet에 하나씩 배치 |
| S3·SQS | 별도 AZ 복제 대상 아님 | AWS 리전 관리형 서비스 사용 |
| Valkey Serverless | 별도 Node 복제 대상 아님 | 두 AZ의 Private Subnet에 연결하고, 가용성·복제는 AWS 관리형 기능 사용 |
| MySQL | 데이터 계층 장애 영향은 별도 판단 필요 | 데이터 계층 설계에서 별도로 결정 |

외부 사용자는 ALB에만 접근하며, Worker Node와 Pod는 Private Subnet에서 실행한다. 평상시 ALB는 두 AZ의 정상 Pod에 요청을 분산하고, 한 AZ 장애 시 남은 AZ의 Pod로만 요청을 전달한다. 필요한 Pod 수·Node 여유 용량은 이후 자원·확장 설계에서 결정한다.


> **결정**
>
> ALB는 두 AZ의 Public Subnet에 배치하고, EKS Worker Node와 Application Pod는 두 AZ의 Private Subnet에 분산한다. 각 AZ에는 외부 통신을 위한 NAT Gateway를 하나씩 둔다.

### 다음 판단

위 배치 원칙 위에서 Pod를 실행할 Worker Node를 어떤 방식으로 운영할지 비교한다. 이후 Pod 네트워크와 핵심 Add-on, ALB에서 Kubernetes Application으로 요청을 전달하는 방식을 설계한다.
