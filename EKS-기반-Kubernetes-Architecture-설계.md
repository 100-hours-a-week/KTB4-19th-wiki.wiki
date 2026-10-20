# EKS 기반 Kubernetes Architecture 설계

앞 문서에서는 V3의 서비스·조직 성장에 따라 Kubernetes를 운영 플랫폼으로 도입하고, Control Plane 운영 부담을 줄이기 위해 EKS를 선택하였다.

이 문서에서는 V2 구조에서 유지할 구성요소와 EKS로 이전할 실행 영역을 먼저 구분한다. 이후 개발·스테이징·운영 환경의 분리 범위, EKS 네트워크 기반, Control Plane 운영 경계, Worker Node와 Application 구조를 순서대로 설계한다.

### 설계 참고

Kubernetes와 EKS를 설계하며 확인하는 운영 기반 개념과 기술적 사실을 정리한다.

이 문서는 설계 판단을 위한 참고 자료이며, 실제 선택과 결정은 각 설계 문서에서 다룬다.

→ [[Kubernetes 운영 기반 개념 정리]]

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

## 2. EKS 네트워크 기반 구조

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

ALB는 두 개를 만들지 않는다. 하나의 AWS 관리형 ALB가 두 AZ에 연결되며, 두 AZ의 Pod를 Target으로 사용한다.

> **결정**
>
> ALB는 두 AZ의 Public Subnet에 배치하고, EKS Worker Node와 Application Pod는 두 AZ의 Private Subnet에 분산한다. 각 AZ에는 외부 통신을 위한 NAT Gateway를 하나씩 둔다.

### 다음 단계

네트워크 기반을 정했으므로, 다음으로 EKS가 Control Plane에서 관리하는 범위와 V3 Platform 팀이 계속 결정해야 하는 운영 범위를 구분한다.

## 3. EKS Control Plane 운영 경계

EKS를 선택함으로써 API Server, Scheduler, Controller Manager, etcd의 실행·고가용성·장애 구성요소 교체는 AWS가 관리한다. 따라서 V3에서는 Control Plane Node 수나 etcd quorum을 직접 구성하지 않는다.

그러나 Cluster를 사용하는 방식까지 AWS가 결정해 주는 것은 아니다. Platform 팀은 EKS가 제공하는 관리형 Control Plane을 어떤 접근 경로와 변경 원칙으로 운영할지 정해야 한다.

### Kubernetes API Endpoint 접근 방식

> **결정**
>
> EKS Kubernetes API Endpoint는 Private Endpoint만 사용한다.
>
> Platform 운영자는 Client VPN으로 VPC 내부의 EKS·운영 도구에 접근하고, 일반 배포는 GitOps와 Argo CD로 처리한다.
>
> 여러 운영자가 Private 운영 도구를 사용해야 하므로, Public API를 열거나 관리용 EC2 하나를 일상 운영의 경유지로 두지 않는다. SSM 관리용 EC2는 긴급·보조 경로로 유지한다.

EKS는 Kubernetes API Endpoint를 인터넷에 공개하거나 VPC 내부에서만 접근하도록 구성할 수 있다. Public Endpoint를 열고 허용 CIDR, IAM, Kubernetes RBAC으로 접근을 제한할 수도 있다.

그러나 V3에서는 Platform 운영자가 EKS 외에도 Grafana·로그·내부 운영 도구를 Private 경로로 사용해야 한다. 이때 운영자·재택 환경·외부 CI의 공인 IP를 Public Endpoint 허용 목록으로 계속 관리하면 변경 대상이 늘어난다. 허용 CIDR을 넓게 열거나 불필요한 주체에 직접 Cluster 접근 권한을 주는 실수도 발생할 수 있다. 일반 도메인 팀의 배포는 Git PR과 Argo CD로 처리할 수 있으므로, 모든 팀원이 Kubernetes API에 직접 접근할 이유도 없다.

| 접근 주체 | V3 접근 방식 | Kubernetes API 직접 접근 |
| --- | --- | --- |
| 입주민 서비스·건물 운영·AI 팀 | Application Repository의 Git PR로 변경 요청 | 하지 않음. Argo CD가 검토된 선언 상태를 반영 |
| CI | 이미지 생성·ECR Push·배포 설정 변경 | 하지 않음 |
| Platform 운영자 | 개인 조직 계정으로 Client VPN 연결 후 VPC 내부 운영 도구 접근 | EKS Access Entry와 Kubernetes RBAC 범위에서 허용 |
| 긴급 운영 경로 | SSM으로 관리용 EC2에 접속 | VPN 장애·제한된 점검·자동화 작업에 사용 |

```text
Platform 운영자 로컬 PC
    │ 개인 조직 계정 인증
    ▼
AWS Client VPN
    │ VPC 내부 접근
    ▼
Customer VPC
    ├── EKS Private Endpoint → EKS Control Plane
    ├── Grafana · 로그 · 내부 운영 도구
    └── 필요한 Private 운영 리소스

SSM 관리용 EC2 (Private Subnet, Public IP·SSH 22번 포트 없음)
    └── 긴급 점검 · 자동화 · VPN 장애 시 보조 경로
```

Platform 운영자는 공용 계정을 사용하지 않는다. Client VPN은 운영자의 개인 조직 계정으로 인증하며, VPN의 네트워크 접근 규칙과 EKS Access Entry·Kubernetes RBAC은 별도로 적용한다. 즉 VPN 연결은 VPC 내부 경로를 제공할 뿐이며, 각 운영자가 Cluster 안에서 수행할 수 있는 조회·변경 범위는 별도 권한으로 제한한다. Client VPN의 구체적인 인증 연동 방식과 역할별 권한은 이후 권한 설계에서 결정한다.

이 선택으로 Public API의 인터넷 노출과 허용 CIDR 관리 부담을 없애고, 여러 Platform 운영자가 각자 VPC 내부 운영 도구를 사용할 수 있다. 대신 Client VPN Endpoint·접속 인증·라우팅·권한 규칙을 추가로 운영해야 한다. 관리용 EC2와 SSM은 일상 운영의 필수 경로가 아니라 긴급 점검·자동화·VPN 장애 상황을 위한 보조 경로로 유지한다.

## 4. Worker Node 실행 방식 비교

EKS는 Control Plane을 AWS가 관리하지만, Application Pod가 실행되는 Worker Node의 생성·업데이트·확장 방식은 별도로 선택해야 한다.

V3의 Platform 팀은 여러 Application의 배포, 환경별 접근 권한, Node 자원 기준과 장애 대응 기준을 운영한다. 따라서 각 방식이 Platform 팀에 어떤 제어 범위와 책임을 추가하는지 비교한다.

### 4.1. Self-managed Node Group

Self-managed Node Group은 EKS Control Plane을 사용하면서, Worker Node EC2의 생명주기를 Platform 팀이 직접 구성하는 방식이다.

| 운영 항목 | Platform 팀의 책임 |
| --- | --- |
| Node 생성 | Launch Template·ASG·AMI·`kubelet`·`containerd`·Bootstrap을 구성해 EC2를 Worker Node로 등록 |
| 업데이트 | 새 버전 AMI와 Node Group을 준비하고, Pod를 옮긴 뒤 기존 Node를 제거 |
| 장애·확장 | ASG의 EC2 교체 외에 Pod Pending에 따른 Node 확장, 종료 전 Pod 이동, 업데이트 실패 대응 기준을 설계 |

| Self-managed Node의 제어 범위 | V3의 현재 조건 |
| --- | --- |
| 자체 AMI와 보안 에이전트, 초기화 스크립트 사용 | 별도 자체 AMI 또는 필수 에이전트 요구사항 없음 |
| Linux 커널·네트워크·`containerd` 설정 변경 | 표준 Linux·`containerd`·Amazon VPC CNI 기반으로 시작 가능 |
| GPU·특수 인스턴스·특수 네트워크 구성 | AI 모델과 GPU 실행은 AI 팀의 RunPod 환경에서 담당 |
| Node 생성·교체 방식을 자체 자동화 체계로 통제 | 기존 Node 운영 자동화 체계 없음 |

Self-managed 방식은 Worker Node 자체를 세밀하게 제어해야 할 때 적합하다. 그러나 현재 V3에서 중요한 것은 Node 내부를 변경하는 것보다, API·SSE·Worker·배치의 서로 다른 실행 특성에 맞춰 안정적으로 Node를 운영하는 것이다.

따라서 Self-managed 방식이 제공하는 제어 범위가 현재 요구사항에 필요한지는 Managed Node Group, Auto Mode, Fargate와 비교해 판단한다.

### 4.2. Managed Node Group

Managed Node Group은 EKS가 우리 AWS 계정 안에 Worker Node용 Auto Scaling Group을 만들고, EKS Optimized AMI 기반 Node의 생성·Cluster 등록·업데이트·종료 절차를 관리하는 방식이다.

| 운영 항목 | EKS가 지원하는 범위 | Platform 팀이 결정할 범위 |
| --- | --- | --- |
| Node 생성·등록 | ASG 생성, EC2 생성, EKS Worker Node 등록 | 인스턴스 유형, Subnet·AZ, 최소·최대 Node 수 |
| Node 업데이트 | 새 AMI Node 생성, 기존 Node Drain·교체 절차 | 업데이트 시작 시점, 최대 동시 교체 수, PDB·여유 용량 |
| 장애 Node | 관리 기능 범위의 상태 확인·교체 절차 활용 | 장애 대응 기준과 Application 가용성 기준 |
| Node 확장 | ASG의 Node 수 변경 기반 제공 | Pod 부족을 감지할 Cluster Autoscaler·Karpenter 등 확장 방식 선택 |
| Pod 배치 | Node Group에 Label·Taint 설정 지원 | API·SSE·Worker·배치의 Node Group 분리와 배치 기준 |

Managed Node Group은 Pod 수나 CPU 사용량을 보고 Node를 자동 확장하는 기능은 아니다. Pod가 Node 부족으로 Pending 상태가 되는 상황에 대응하려면 별도의 Node Auto Scaling 방식을 함께 선택해야 한다.

V3는 자체 AMI·커널·GPU·특수 Node 초기화 요구사항이 없고, 여러 Application의 안정적인 배포·업데이트 기준을 먼저 정립해야 한다. 따라서 표준 EKS Optimized AMI와 Node 생명주기 관리 절차를 활용할 수 있는 Managed Node Group은 V3의 유력한 후보로 본다.
