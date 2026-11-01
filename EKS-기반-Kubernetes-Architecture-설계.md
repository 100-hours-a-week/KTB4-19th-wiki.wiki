# EKS 기반 Kubernetes Architecture 설계

앞 문서에서는 V3의 서비스·조직 성장에 따라 Kubernetes를 운영 플랫폼으로 도입하고, Control Plane 운영 부담을 줄이기 위해 EKS를 선택하였다.

이 문서에서는 V3 서비스의 실행·네트워크·운영 경계를 Kubernetes와 AWS 위에서 어떻게 구성할지 설계한다.

### 설계 참고

Kubernetes·EKS의 상세 개념은 [Kubernetes 운영 기반 개념 정리](https://github.com/100-hours-a-week/KTB4-19th-wiki/wiki/Kubernetes-%EC%9A%B4%EC%98%81-%EA%B8%B0%EB%B0%98-%EA%B0%9C%EB%85%90-%EC%A0%95%EB%A6%AC)에서 확인한다.

<a name="architecture-overview"></a>

<details>
<summary><h2>1. 전체 인프라·환경 구조</h2></summary>

V3의 목표는 V2의 AWS 기반 구성요소를 모두 Kubernetes 안으로 옮기는 것이 아니다. 데이터와 외부 서비스는 기존 AWS·외부 환경에 유지하고, ECS Fargate에서 실행하던 Application 영역만 EKS로 전환한다.

<details>
<summary><strong>1.1. V2 구성요소와 EKS 이전 범위</strong></summary>

| 구분 | V3 방향 |
| --- | --- |
| VPC | 기존 V2 VPC를 재사용한다. `/16` CIDR을 사용하므로 EKS Node와 Pod를 수용할 IP 공간은 충분하다고 본다. |
| MySQL | Kubernetes Pod로 이전하지 않고 기존 Cluster 밖의 데이터 계층으로 유지한다. 이미 구축한 MySQL 운영 구조를 EKS 안으로 다시 옮겨 복제·백업·복구 책임을 늘리지 않는다. |
| Redis | V2에서 직접 EC2 Instance로 운영한 구성을 유지한다. |
| RabbitMQ | 챗봇 비동기 요청을 보관하는 EKS 내부 Stateful Workload로 운영한다. |
| S3 | Cluster 밖 AWS 서비스로 유지한다. |
| Qdrant | Stateful 데이터 계층이므로 Kubernetes Pod로 이전하지 않고 Cluster 밖에 분리한다. 저장소·백업·복구 방식은 MySQL과 함께 데이터 계층 설계에서 다룬다. |
| AI API·Embedding | AI API와 `embedding-service`는 EKS 실행 대상으로 포함한다. `embedding-service`는 AWS GPU Node에서 벡터를 생성하고, 생성형 모델 추론은 RunPod 외부 환경을 호출한다. |
| Frontend | S3 기반 정적 Frontend 제공 방식을 유지한다. |
| Application 실행 | ECS Fargate의 API·Document Worker 실행 영역을 EKS의 `resident-api`, `manager-api`, `sse-connection`, AI 요청 Consumer, 색인 Worker, AI API·`embedding-service`, 정기 작업으로 전환한다. |

EKS는 여러 Application을 독립적으로 배포·확장·운영하는 실행 플랫폼 역할을 맡는다. MySQL의 복제·백업·복구 방식은 이후 데이터 계층 설계에서 계속 관리한다.

</details>

<details>
<summary><strong>1.2. 개발·스테이징·운영 환경 분리 범위</strong></summary>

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

</details>

<details>
<summary><strong>1.3. Cluster 분리 재검토 기준</strong></summary>

Namespace, RBAC, ResourceQuota, 전용 Node Group으로 환경 간 영향을 충분히 제한할 수 있다. 다만 Cluster 자체의 변경은 모든 Namespace가 공유한다.

다음 상황에서는 `prod Cluster`와 `non-prod Cluster` 분리를 재검토한다.

- Kubernetes 버전, CNI·CoreDNS 등 Add-on, Node Group 변경을 운영 적용 전에 독립 Cluster에서 반복 검증해야 하는 경우
- 개발·스테이징 부하가 환경별 정책과 전용 Node Group만으로도 운영에 영향을 주는 경우
- 운영 환경에 더 강한 접근 격리와 변경 승인 절차가 요구되는 경우
- 추가 Cluster의 비용과 운영 부담을 감당할 Platform 운영 역량이 확보된 경우

</details>
</details>

---

<a name="network-foundation"></a>

<details>
<summary><h2>2. EKS 네트워크 기반 구조</h2></summary>

V2에서는 비용과 운영 범위를 고려해 AZ 전체 중단을 수용하였다. V3에서는 전국 서비스의 민원·AI·SSE 흐름이 하나의 AZ 장애로 모두 멈추지 않도록, 계속 처리해야 하는 실행·통신 경로를 두 AZ에 분산한다.

<details>
<summary><strong>2.1. 멀티 AZ 구성 대상과 장애 대응</strong></summary>

| 구성요소 | 단일 AZ 장애 시 피해 | 멀티 AZ 대응 |
| --- | --- | --- |
| ALB | 연결된 Target Pod가 한 AZ에만 있으면 해당 AZ 장애 시 사용자 HTTPS 요청 전체 실패 | ALB 하나를 두 AZ의 Public Subnet에 연결해 정상 Pod로 요청 전달 |
| EKS Worker Node | 같은 AZ의 API·SSE·Worker Pod가 함께 중단 | 두 AZ의 Private Subnet에 분산 |
| API·SSE Pod | 민원·조회와 실시간 상태 전달이 모두 중단 | 두 AZ의 Node에 분산해 남은 AZ에서 계속 처리 |
| NAT Gateway | RunPod 생성형 모델 호출이 해당 AZ의 NAT에 의존하면 통신 중단 | 각 AZ의 Public Subnet에 하나씩 배치 |
| S3 | AWS 리전 관리형 서비스 | 별도 AZ 복제 대상이 아님 |
| RabbitMQ | 챗봇 요청 유실·처리 지연 영향 | EKS 내 Stateful Workload로 운영하며, Replica·EBS·AZ 분산·복구 기준은 MQ 상세 설계에서 결정 |
| Redis·Qdrant | Stateful 데이터 계층 장애 영향 | Kubernetes와 분리하고, 가용성·복제·백업·복구는 데이터 계층 설계에서 별도 결정 |
| MySQL | 데이터 계층 장애 영향은 별도 판단 필요 | 데이터 계층 설계에서 별도로 결정 |

외부 사용자는 ALB에만 접근하며, Worker Node와 Pod는 Private Subnet에서 실행한다. 평상시 ALB는 두 AZ의 정상 Pod에 요청을 분산하고, 한 AZ 장애 시 남은 AZ의 Pod로만 요청을 전달한다. 필요한 Pod 수·Node 여유 용량은 이후 자원·확장 설계에서 결정한다.

ALB는 두 개를 만들지 않는다. 하나의 AWS 관리형 ALB가 두 AZ에 연결되며, 두 AZ의 Pod를 Target으로 사용한다.

> **결정**
>
> ALB는 두 AZ의 Public Subnet에 배치하고, EKS Worker Node와 Application Pod는 두 AZ의 Private Subnet에 분산한다. 각 AZ에는 외부 통신을 위한 NAT Gateway를 하나씩 둔다.

</details>

**다음 단계**

네트워크 기반을 정했으므로, 다음으로 EKS가 Control Plane에서 관리하는 범위와 V3 Platform 팀이 계속 결정해야 하는 운영 범위를 구분한다.

</details>

---

<a name="control-plane-boundary"></a>

<details>
<summary><h2>3. EKS Control Plane 운영 경계</h2></summary>

EKS를 선택함으로써 API Server, Scheduler, Controller Manager, etcd의 실행·고가용성·장애 구성요소 교체는 AWS가 관리한다. 따라서 V3에서는 Control Plane Node 수나 etcd quorum을 직접 구성하지 않는다.

그러나 Cluster를 사용하는 방식까지 AWS가 결정해 주는 것은 아니다. Platform 팀은 EKS가 제공하는 관리형 Control Plane을 어떤 접근 경로와 변경 원칙으로 운영할지 정해야 한다.

<details>
<summary><strong>3.1. Kubernetes API Endpoint 접근 방식</strong></summary>

> **결정**
>
> EKS Kubernetes API Endpoint는 Private Endpoint만 사용한다.
>
> Platform 운영자는 SSM으로 Private Subnet의 관리용 EC2에 접속해 `kubectl`을 실행하고, 일반 배포는 GitOps와 Argo CD로 처리한다.
>
> 현재 운영 인원과 예산에서는 Client VPN Endpoint를 상시 운영하기보다, 관리용 EC2 한 대를 통한 제한된 관리 경로를 우선 사용한다.

EKS는 Kubernetes API Endpoint를 인터넷에 공개하거나 VPC 내부에서만 접근하도록 구성할 수 있다. Public Endpoint를 열고 허용 CIDR, IAM, Kubernetes RBAC으로 접근을 제한할 수도 있다.

Public Endpoint를 열면 운영자·재택 환경·외부 CI의 공인 IP를 허용 목록으로 계속 관리해야 한다. 허용 CIDR을 넓게 열거나 불필요한 주체에 직접 Cluster 접근 권한을 주는 실수도 발생할 수 있다. 일반 도메인 팀의 배포는 Git PR과 Argo CD로 처리할 수 있으므로, 모든 팀원이 Kubernetes API에 직접 접근할 이유도 없다.

| 접근 주체 | V3 접근 방식 | Kubernetes API 직접 접근 |
| --- | --- | --- |
| 입주민 서비스·건물 운영·AI 팀 | Application Repository의 Git PR로 변경 요청 | 하지 않음. Argo CD가 검토된 선언 상태를 반영 |
| CI | 이미지 생성·ECR Push·배포 설정 변경 | 하지 않음 |
| Platform 운영자 | 개인 IAM 계정으로 SSM Session Manager를 통해 관리용 EC2에 접속 | EKS Access Entry와 Kubernetes RBAC 범위에서 허용 |

```text
Platform 운영자 로컬 PC
    │ 개인 IAM 계정 인증
    ▼
SSM Session Manager
    │ 관리 세션
    ▼
관리용 EC2 (Private Subnet, Public IP·SSH 22번 포트 없음)
    │ `kubectl` · `helm` 등 관리 도구 실행
    ▼
EKS Private Endpoint → EKS Control Plane
```

관리용 EC2는 EKS 관리 도구를 실행하는 경유지일 뿐이다. Platform 운영자는 공용 계정을 사용하지 않고, 개인 IAM 계정의 SSM 접근 권한으로 관리 세션을 시작한다. 이후 Cluster 안에서 수행할 수 있는 조회·변경 범위는 EKS Access Entry와 Kubernetes RBAC으로 별도로 제한한다.

이 선택으로 Public API의 인터넷 노출과 Client VPN의 상시 Endpoint·연결 비용을 피한다. 대신 운영자는 관리용 EC2를 경유해야 하며, 여러 Private 운영 도구를 다수의 운영자가 일상적으로 사용하게 되면 Client VPN 도입을 다시 검토한다.

</details>

</details>

---

<a name="worker-node-options"></a>

<details>
<summary><h2>4. Worker Node 실행 방식 비교</h2></summary>

**V3의 선택**

V3는 **Managed Node Group + Karpenter**로 Worker Node를 운영한다.

```text
기본 용량  ── Managed Node Group
              API·SSE·RabbitMQ·Cluster 운영 구성요소를 항상 실행

초과 수요  ── Karpenter
              Pending Pod 발생 → 조건에 맞는 Node 생성 → 수요 감소 시 Node 정리
```

Node 생성·등록·업데이트의 표준 절차는 EKS에 맡긴다. Platform 팀은 Application별 Node 배치와 확장 기준을 관리한다.

<details>
<summary><strong>4.1. Self-managed Node Group</strong></summary>

Self-managed Node Group은 EKS Control Plane을 사용하면서, Worker Node EC2의 생명주기를 Platform 팀이 직접 구성하는 방식이다.

| 운영 항목 | Platform 팀의 책임 |
| --- | --- |
| Node 생성 | Launch Template·ASG·AMI·`kubelet`·`containerd`·Bootstrap을 구성해 EC2를 Worker Node로 등록 |
| 업데이트 | 새 버전 AMI와 Node Group을 준비하고, Pod를 옮긴 뒤 기존 Node를 제거 |
| 장애·확장 | ASG의 EC2 교체 외에 Pod Pending에 따른 Node 확장, 종료 전 Pod 이동, 업데이트 실패 대응 기준을 설계 |

| Self-managed Node의 제어 범위 | V3의 현재 조건 |
| --- | --- |
| ASG·Node 등록·교체 절차까지 자체 자동화 체계로 통제 | 기존 Node 생명주기 자동화 체계 없음 |
| Linux 커널·네트워크·`containerd` 설정 변경 | 표준 Linux·`containerd`를 사용하고, CNI·NetworkPolicy 방식은 이후 설계에서 결정 |
| GPU·특수 인스턴스·특수 네트워크 구성 | `embedding-service`의 AWS GPU Node 실행을 가정하되, GPU NodePool·Node Group 구성은 이후 결정 |
| EKS가 지원하지 않는 Node 생명주기·ASG 운영 방식을 직접 구현 | 현재 해당 요구사항 없음 |

Custom AMI·보안 Agent·초기화 스크립트는 Managed Node Group에서도 Launch Template을 연결해 구성할 수 있다. 따라서 이것만으로 Self-managed를 선택할 이유가 되지는 않는다.

Self-managed 방식의 핵심 제어 범위는 ASG, Node 등록, 업데이트·Drain·교체 절차 자체를 팀이 직접 구성하는 데 있다. V3에는 이 생명주기 절차까지 자체 운영해야 할 요구가 없으므로, Node 내부 설정의 선택권은 유지하면서 반복적인 Node 생명주기 관리는 EKS에 맡긴다.

</details>

<details>
<summary><strong>4.2. Managed Node Group</strong></summary>

Managed Node Group은 EKS가 우리 AWS 계정 안에 Worker Node용 Auto Scaling Group을 만들고, Node의 생성·Cluster 등록·업데이트·종료 절차를 관리하는 방식이다.

| 운영 항목 | EKS가 지원하는 범위 | Platform 팀이 결정할 범위 |
| --- | --- | --- |
| Node 생성·등록 | ASG 생성, EC2 생성, EKS Worker Node 등록 | 인스턴스 유형, Subnet·AZ, 최소·최대 Node 수 |
| Node 업데이트 | 새 AMI Node 생성, 기존 Node Drain·교체 절차 | 업데이트 시작 시점, 최대 동시 교체 수, PDB·여유 용량 |
| 장애 Node | 관리 기능 범위의 상태 확인·교체 절차 활용 | 장애 대응 기준과 Application 가용성 기준 |
| Node 확장 | ASG의 Node 수 변경 기반 제공 | Pod 부족을 감지할 Cluster Autoscaler·Karpenter 등 확장 방식 선택 |
| Pod 배치 | Node Group에 Label·Taint 설정 지원 | API·SSE·Worker·배치의 Node Group 분리와 배치 기준 |
| Node 실행 환경 | 표준 EKS Optimized AMI의 릴리스·등록 절차 제공 | 표준·Custom AMI 선택, Launch Template 추가 설정 |
| Pod 네트워크 | CNI·Add-on이 동작할 EKS 호환 실행 기반 제공 | 다음 단계에서 CNI·NetworkPolicy 구현 방식·설치·업데이트 기준 선택 |

Managed Node Group은 Pod 수나 CPU 사용량을 보고 Node를 자동 확장하는 기능은 아니다. Pod가 Node 부족으로 Pending 상태가 되는 상황에 대응하려면 별도의 Node Auto Scaling 방식을 함께 선택해야 한다.

V3는 현재 자체 AMI·커널·특수 Node 초기화 요구사항이 확정되지 않았고, 여러 Application의 안정적인 배포·업데이트 기준을 먼저 정립해야 한다. `embedding-service`의 GPU 실행은 별도 GPU Node Group 또는 GPU NodePool로 분리할 수 있다. 따라서 표준 EKS Optimized AMI와 Node 생명주기 관리 절차를 활용하는 Managed Node Group을 V3의 기본 실행 기반으로 선택한다.

> **관련 개념**
>
> Managed Node Group의 표준 AMI·Node IAM Role·User Data·Bootstrap과 CNI 선택권에 대한 상세 설명은 [Managed Node Group의 Node 초기화·표준 AMI·CNI 선택](https://github.com/100-hours-a-week/KTB4-19th-wiki/wiki/Kubernetes-%EC%9A%B4%EC%98%81-%EA%B8%B0%EB%B0%98-%EA%B0%9C%EB%85%90-%EC%A0%95%EB%A6%AC#managed-node-group-details)에 정리하였다.

</details>

<details>
<summary><strong>4.3. Karpenter 기반 Node 확장</strong></summary>

Managed Node Group은 API·SSE와 Cluster 운영 구성요소가 항상 실행될 최소 Node 용량을 유지한다. 그러나 트래픽·SSE 연결 수·작업량이 증가해 새 Pod를 기존 Node에 배치하지 못하면, 별도의 Node Auto Scaling 방식이 필요하다.

Karpenter는 배치되지 못한 Pending Pod를 확인하고, Pod의 CPU·Memory·GPU·Label·Taint 조건과 NodePool 정책에 맞는 EC2 Node를 생성한다.

```text
API·SSE·Worker·정기 작업의 Pod 증가
        ↓
기존 Node에 배치할 공간 부족
        ↓
Pending Pod 발생
        ↓
Karpenter가 필요한 Node 생성
        ↓
Pod 배치
        ↓
수요 감소 시 불필요한 Node 정리
```

따라서 Karpenter는 Worker·배치 전용이 아니다. API 요청량, SSE 연결 수, Worker 작업량 등 어떤 원인으로든 Pod 수가 늘어 Node가 부족해지면 해당 Pod 조건에 맞춰 확장한다.

V3에서는 Managed Node Group이 기본 용량을 유지하고, Karpenter가 초과 수요를 수용한다. Worker·정기 작업·GPU Embedding은 필요한 인스턴스 사양이 크게 달라질 수 있으므로, NodePool을 분리해 별도 확장 정책을 적용할 수 있다.

**V3의 선택 근거**

Cluster Autoscaler를 사용하면 API·SSE·Worker·GPU별 Node Group의 인스턴스 사양과 최대 수를 미리 정해야 한다. 현재는 Workload별 Requests·Limits와 GPU·CPU·Memory 요구량이 확정되지 않아, 이 구조를 초기에 고정하면 사용하지 않는 Node Group과 유휴 용량이 생길 수 있다.

Karpenter는 Pending Pod의 CPU·Memory·GPU·배치 조건을 기준으로, Platform 팀이 NodePool에 허용한 범위 안에서 Node를 선택한다. 따라서 안정적으로 유지해야 하는 기본 용량은 Managed Node Group으로, 수요와 사양이 달라지는 초과 용량은 Karpenter로 운영한다.

> Platform 팀은 NodePool의 인스턴스 계열·AZ·On-Demand/Spot·총 CPU·Memory 상한과 Pod `requests`, PDB, 분산 기준을 계속 관리한다.

> **관련 개념**
>
> Cluster Autoscaler와 Karpenter의 확장 방식·상한 차이는 [Cluster Autoscaler와 Karpenter 비교](https://github.com/100-hours-a-week/KTB4-19th-wiki/wiki/Kubernetes-%EC%9A%B4%EC%98%81-%EA%B8%B0%EB%B0%98-%EA%B0%9C%EB%85%90-%EC%A0%95%EB%A6%AC#cluster-autoscaler-karpenter-comparison)에 정리하였다.
>
> Pending Pod의 Node 생성 흐름과 NodePool·EC2NodeClass의 역할은 [Karpenter](https://github.com/100-hours-a-week/KTB4-19th-wiki/wiki/Kubernetes-%EC%9A%B4%EC%98%81-%EA%B8%B0%EB%B0%98-%EA%B0%9C%EB%85%90-%EC%A0%95%EB%A6%AC#karpenter)에 정리하였다.

</details>

<details>
<summary><strong>4.4. EKS Auto Mode</strong></summary>

EKS Auto Mode는 EKS Control Plane 관리 범위를 Worker Node와 핵심 Data Plane 구성요소까지 넓힌 방식이다. Managed Node Group과 달리 Node를 만들기 위한 AMI·OS·Bootstrap 설정을 팀이 직접 정하지 않는다.

**Node 생성 정책과 실제 실행의 분리**

Auto Mode에서도 Platform 팀은 NodePool·NodeClass를 작성한다. 이는 AWS에 "어떤 조건의 Node를 만들어도 되는가"를 전달하는 Kubernetes 정책이다.

```text
NodePool
  Worker는 On-Demand, 두 AZ, CPU·Memory 계열 EC2만 허용
        ↓ 참조
NodeClass
  V3 Private Subnet, Node Security Group, 임시 디스크 정책 사용
        ↓
EKS Auto Mode
  AWS가 선택한 AMI·OS·Runtime으로 관리형 EC2 Node를 생성하고 Cluster에 등록
```

NodeClass는 Auto Mode에서 Platform 팀이 사용하는 **관리형 Launch Template에 가까운 설정 창구**다. 그러나 Launch Template과 동일한 리소스는 아니다.

| 구분 | 일반 EKS: Managed Node Group·직접 Karpenter | EKS Auto Mode |
| --- | --- | --- |
| Node 생성 정책 | Managed Node Group은 Launch Template, Karpenter Node는 NodePool·EC2NodeClass | NodePool·NodeClass |
| 직접 지정 가능한 범위 | AMI·User Data·`kubelet` 옵션·OS 설정까지 가능 | Subnet·Security Group·Node IAM Role·디스크·네트워크 정책 |
| AWS가 결정하는 범위 | 팀이 선택한 사양을 기준으로 ASG·EC2 생성 절차 지원 | AMI·OS·Runtime·Bootstrap·내부 Launch Template·Node 교체 |
| 확장 Controller | Cluster 안에 설치한 Karpenter를 팀이 운영 | AWS 관리형 Karpenter 기반을 AWS가 운영 |

Auto Mode도 Karpenter 기반으로 Pending Pod에 맞춰 Node를 확장한다. 다만 일반 EKS에서는 Cluster 안의 Karpenter Controller를 팀이 설치·업데이트·관측하고, Auto Mode에서는 AWS 관리 영역의 실행 기반이 이를 담당한다. 따라서 Auto Mode에서는 NodePool·NodeClass로 Node 조건을 정할 수 있지만, Controller와 Node 내부 구성은 AWS 관리 범위에 속한다.

**AWS가 함께 관리하는 Data Plane 구성요소**

일반 EKS에서는 Node 외에도 VPC CNI, CoreDNS, EBS CSI, AWS Load Balancer Controller, Pod Identity Agent를 설치·업데이트하고 각 구성요소의 IAM 권한과 동작을 관리해야 한다. Auto Mode는 이 구성요소를 AWS 관리 방식으로 제공한다.

| 구성요소 | 일반 EKS: Managed Node Group·직접 Karpenter | EKS Auto Mode |
| --- | --- | --- |
| Pod 네트워크 | `aws-node` VPC CNI Add-on을 설치·업데이트하고 설정 관리 | AWS 내장 네트워크 기능이 Pod IP·ENI·Prefix 관리 |
| Cluster DNS | CoreDNS Deployment의 Replica·업데이트 관리 | Node의 AWS 관리 DNS 서비스 사용 |
| Block Storage | EBS CSI Add-on·IAM·StorageClass 관리 | EBS 연동 구성요소를 AWS가 관리, StorageClass 정책은 팀이 정의 |
| ALB·NLB | Load Balancer Controller와 IAM 권한을 설치·관리 | 지원되는 Service·Ingress 설정을 바탕으로 AWS가 생성·연결 |
| Pod IAM | Pod Identity Agent 또는 IRSA 구성 | Pod Identity 실행 기반 제공, Role과 ServiceAccount 연결은 팀이 정의 |

Auto Mode에서는 기존 `aws-node` DaemonSet 환경 변수, `ENIConfig`, 직접 설치한 Load Balancer Controller의 설정을 그대로 사용할 수 없다. Calico·Cilium 같은 대체 CNI도 사용할 수 없다.

**Auto Mode의 장점과 제약**

| 관점 | 얻는 점 | 제약·대가 |
| --- | --- | --- |
| Node 운영 | AMI·OS 패치·Node 교체·Karpenter 운영 부담 감소 | AMI·User Data·`kubelet`·OS 설정을 직접 제어할 수 없음 |
| 확장·가용성 | Pending Pod 기반 Node 생성, 빈 Node 정리, EC2 상태·Spot 중단 대응 자동화 | PDB·Replica·Pod 분산이 부실하면 Node 교체가 Application 중단으로 이어질 수 있음 |
| 네트워크·DNS | Pod IP·ENI·Prefix·Cluster DNS 운영 부담 감소 | `aws-node` 세부 설정, `ENIConfig`, Calico·Cilium 사용 불가 |
| AWS 연동 | EBS·ALB/NLB·Pod Identity 실행 기반의 설치·업데이트 부담 감소 | 지원되는 Service·Ingress·Pod IAM 방식 안에서 구성해야 함 |
| 장애 분석 | Node가 교체되는 구조로 OS 패치·불량 Node 대응 단순화 | SSH·SSM 접속, Custom AMI, 호스트 수준 Agent 설치 불가. 로그·진단 도구 중심으로 운영 방식 전환 필요 |
| 비용 | 별도 Controller와 Node 운영 작업 감소 | EC2 비용 외 Auto Mode Node 관리비 발생 |

> **관련 개념**
>
> Auto Mode에서 SSH·SSM 없이 Node 상태와 로그를 확인하는 방법은 [EKS Auto Mode의 Node 접근 제한과 장애 분석 방식](https://github.com/100-hours-a-week/KTB4-19th-wiki/wiki/Kubernetes-%EC%9A%B4%EC%98%81-%EA%B8%B0%EB%B0%98-%EA%B0%9C%EB%85%90-%EC%A0%95%EB%A6%AC#eks-auto-mode-node-operations)에 정리하였다.

Auto Mode Node는 수정하는 서버보다 **교체되는 실행 기반**에 가깝다. AWS는 보안 패치와 구성요소 갱신을 위해 Node를 새 Node로 교체하며, Node의 최대 수명은 21일이다. 따라서 Application의 Replica, PDB, Pod 분산과 NodePool 중단 예산은 Auto Mode에서도 Platform 팀이 설계해야 한다.

**V3 팀 상황과의 적합성 검토**

V2에서는 인프라 담당 2명이 VPC·보안·배포·관측·Database 복구를 함께 맡았다. 따라서 ECS Fargate를 선택해 EC2 Host·OS·Container 실행 기반의 운영 부담을 AWS에 맡기고, 팀은 Application 배포와 서비스 상태에 집중했다.

V3도 EKS를 통해 Control Plane의 고가용성·복구·버전 관리는 AWS에 맡긴다. 다만 전국 서비스의 API·SSE·Worker·배치가 공통 Cluster 위에서 실행되고, 이를 담당할 Platform 팀이 생긴다. 이 단계에서는 서비스 실행 기반인 Data Plane까지 AWS에 전부 위임할지, Platform 팀이 운영 기준과 변경 통제권을 유지할지를 별도로 검토해야 한다.

| 구분 | V2 ECS Fargate | V3 EKS + Managed Node Group | V3 EKS Auto Mode |
| --- | --- | --- | --- |
| AWS에 위임하는 범위 | Container Host와 실행 환경 | Control Plane, Node Group 생명주기 절차 | Control Plane, Node·확장·핵심 Data Plane 구성요소 |
| 팀이 통제하는 범위 | Task 정의·배포·Network·관측 | Node AMI·교체 시점·CNI·Add-on·Node 접근을 포함한 Data Plane | Pod·NodePool·NodeClass와 지원되는 Kubernetes 설정 |
| 현재 팀 상황에서의 의미 | 소수 인력이 Host 운영을 줄이기 위한 선택 | Control Plane 부담은 줄이되, 서비스 실행 기반의 운영 기준은 팀이 유지 | Data Plane 운영 부담도 줄지만, AWS가 정한 운영 모델 안에서 구성 |

V3의 API·SSE·Worker·배치는 각각 실행 시간과 확장 방식이 다르다. 특히 SSE는 연결이 유지되는 동안 Node 용량을 계속 사용하고, Worker·일일 작업은 실행 시점에 따라 Node 수요가 달라진다. Platform 팀은 이 특성에 맞는 Node Group 분리, Node 접근 및 장애 분석 절차, Pod 네트워크·보안 정책, 변경 전 검증 기준을 운영해야 한다.

V3에서 필요한 운영 범위와 Auto Mode의 제약을 비교하면 다음과 같다.

| V3에서 필요한 범위 | Auto Mode에서의 제약 |
| --- | --- |
| **장애·변경 통제** — 필요하면 Node 내부 상태를 확인하고, 팀의 점검·배포 일정에 맞춰 교체 | Node를 수정하는 대신 교체하는 모델이다. SSH·SSM 직접 접근과 Node의 AMI·Bootstrap 변경이 제한된다. |
| **네트워크·보안 선택권** — Application 간 통신 경계와 NetworkPolicy 요구에 맞는 구현 방식 선택 | CNI와 NetworkPolicy 구현 방식이 AWS 내장 기능으로 정해진다. Calico·Cilium, `ENIConfig` 등의 방식은 사용할 수 없다. |
| **운영 도구 확장성** — 서비스 성장에 맞춰 보안·관측 Agent, Node 초기화, 장애 대응 절차를 공통 기준으로 추가 | Custom AMI·User Data·호스트 접근이 제한된다. Host 수준 도구는 AWS가 허용하는 방식 안에서만 구성해야 한다. |
| **비용 통제** — 최소 Node와 확장 상한을 팀의 실제 사용량에 맞춰 산정 | EC2 비용 외에 Auto Mode 관리형 Node 비용이 추가된다. RPS·SSE 연결 수만으로는 이 비용을 계산할 수 없으며, Requests·Limits와 인스턴스 후보가 정해진 뒤 비교해야 한다. |

따라서 V3 초기 Data Plane의 기본 방식으로 EKS Auto Mode를 도입하는 것은 적절하지 않다고 판단했다. EKS 선택으로 Control Plane의 고가용성·복구·버전 관리 부담을 AWS에 위임하였다. 반면 전국 서비스의 실행 기반은 Platform 팀이 공통 네트워크·보안·관측·장애 대응 기준을 발전시키며 운영할 수 있도록, AWS가 정한 Auto Mode의 관리 범위에 두지 않기로 하였다.

결과적으로 Control Plane과 Managed Node Group의 Node 생명주기 절차는 계속 EKS에 맡기면서, V3 서비스에 필요한 Data Plane의 운영 기준과 확장 선택권은 팀이 가지고 있는것이 옳다고 본다.

</details>

<details>
<summary><strong>4.5. EKS Fargate</strong></summary>

EKS Fargate는 EC2 Worker Node를 구성하지 않고, Fargate Profile 조건에 맞는 Pod마다 AWS가 전용 실행 환경을 제공하는 방식이다.

Managed Node Group에서는 여러 Pod가 하나의 EC2 Node 자원을 공유한다. 반면 Fargate는 Pod마다 CPU·Memory·네트워크가 분리된 실행 환경을 만든다.

```text
Managed Node Group
EC2 Worker Node
 ├─ resident-api Pod
 ├─ manager-api Pod
 └─ AI 요청 Consumer Pod

EKS Fargate
Fargate 실행 환경 1 ─ resident-api Pod
Fargate 실행 환경 2 ─ manager-api Pod
Fargate 실행 환경 3 ─ AI 요청 Consumer Pod
```

**Fargate Profile로 실행 대상 지정**

Fargate는 Namespace와 Label 조건을 가진 Fargate Profile로 실행 대상을 정한다.

```text
Fargate Profile
  namespace: prod
  label: workload=api
        ↓
prod Namespace의 workload=api Pod만 Fargate 실행
```

조건에 맞지 않는 Pod는 Fargate에서 실행되지 않는다. Profile은 수정할 수 없으므로, 조건을 변경하려면 새 Profile을 만들고 기존 Profile을 교체해야 한다.

**Node 운영을 없애는 대신 Pod 단위로 실행**

| 구분 | Managed Node Group | EKS Fargate |
| --- | --- | --- |
| 실행 단위 | 여러 Pod를 수용하는 EC2 Node | Pod 하나당 전용 실행 환경 |
| Node 운영 | Node Group·AMI·OS 패치·교체 정책 관리 | AWS가 실행 환경 생성·패치·교체 |
| Node 확장 | Cluster Autoscaler·Karpenter 등 별도 선택 | Pod 생성 시 AWS가 Pod 전용 실행 환경 생성 |
| 자원 배치 | 여러 Pod를 하나의 Node에 배치해 여유 자원 공유 가능 | Pod별로 독립 실행되어 Node Packing 없음 |
| Node 접근 | EC2·SSM 등 운영 방식 선택 가능 | Host 접근 불가 |

Fargate에서는 Node Group이나 Karpenter를 설치해 Node 수를 늘릴 필요가 없다. HPA가 API Pod 수를 늘리면, 새 Pod마다 Fargate 실행 환경이 생성된다.

**Pod 자원 요청과 비용**

Fargate는 Pod의 CPU·Memory `requests`를 기준으로 실행 환경 크기를 정한다. 컨테이너들의 요청량에 Kubernetes 구성요소 운영을 위한 Memory가 추가되고, AWS가 제공하는 CPU·Memory 조합 중 더 큰 단위로 실행된다.

```text
Pod Container의 CPU·Memory requests
        ↓
Fargate 내부 kubelet·kube-proxy·containerd 운영 Memory 추가
        ↓
지원되는 Fargate CPU·Memory 조합으로 반올림
        ↓
실제 실행 용량과 비용 결정
```

따라서 Fargate에서는 `requests`를 실제 필요량보다 크게 설정하면 Pod마다 유휴 자원 비용이 발생한다. 여러 Pod가 하나의 Node의 여유 자원을 함께 활용할 수 있는 Managed Node Group과 차이가 있다.

**실행·저장소·네트워크 제약**

| 영역 | Fargate 제약 | V3에서 확인할 점 |
| --- | --- | --- |
| Node 기능 | SSH·SSM, Privileged Container, `HostNetwork`, `HostPort` 사용 불가 | Host 수준 보안·관측·디버깅 도구가 필요한가 |
| DaemonSet | 사용자 DaemonSet 실행 불가 | Node Exporter, 보안 Agent, 자체 Log Agent 등을 Node마다 배포할 수 없음 |
| 저장소 | EBS Volume 연결 불가. 임시 저장소 또는 EFS Static Volume 사용 | MySQL·Redis·Qdrant·S3는 Cluster 밖에 있으므로 API 실행에는 직접 제약이 적다. EBS가 필요한 RabbitMQ StatefulSet은 Fargate 대상이 될 수 없다. |
| 네트워크 | Amazon VPC CNI 기반이며 대체 CNI 사용 불가 | Calico·Cilium 등 CNI 선택 범위가 제한됨 |
| 배치 | `topologySpreadConstraints` 미지원, Node Label·Taint 기반 분리 불가. 여러 AZ Subnet을 Profile에 넣어도 균등 분산은 보장되지 않음 | API·SSE·Worker를 Node 단위로 분리하거나 AZ 간 균등 분산하기 어려움 |
| 가속기 | GPU 미지원 | AWS GPU Node에서 실행할 Embedding Workload에는 사용할 수 없음 |

Fargate Pod는 Private Subnet에서 실행되며, ALB·NLB는 Pod IP를 Target으로 연결할 수 있다. 따라서 일반 HTTP API를 ALB 뒤에서 실행하는 구조 자체는 가능하다.

**V3 Workload에 적용할 때의 고려 사항**

| Workload | Fargate에서 가능한 점 | 고려할 제약 |
| --- | --- | --- |
| `resident-api`·`manager-api` | HPA로 Pod를 늘리고, Pod 단위로 격리 가능 | Replica마다 전용 실행 비용이 발생 |
| `sse-connection` | 장시간 연결을 유지하는 Pod 실행 가능 | 연결 Pod마다 CPU·Memory 실행 환경이 계속 유지되어 비용과 자원 효율을 확인해야 함 |
| AI 요청 Consumer | MQ Consumer Pod 실행 가능 | Worker와 API를 같은 Node에 효율적으로 배치하거나, Worker 전용 Node 정책을 적용할 수 없음 |
| RabbitMQ StatefulSet | 해당 없음 | EBS Volume이 필요하므로 Fargate에서 실행할 수 없음 |
| 정기 작업 | Job·CronJob 실행 가능 | 실행 종료 후 Fargate 비용은 종료된다. 다만 완료된 Job·Pod가 누적되지 않도록 TTL·정리 정책이 필요 |
| Cluster 운영 구성요소 | 일부 일반 Pod는 실행 가능 | DaemonSet을 전제로 하는 보안·관측 구성요소는 사용할 수 없음 |

**V3 팀 상황과의 적합성 검토**

V2는 소수 인력이 Host·OS 운영을 줄이기 위해 ECS Fargate를 선택했다. EKS Fargate도 Node Group·AMI·OS 패치를 직접 운영하지 않는다는 장점이 있다.

> **현재 판단**
>
> V3의 기본 Data Plane은 Node 배치·확장·네트워크·보안·관측 기준을 Platform 팀이 구성할 수 있는 방식으로 운영한다. 따라서 API·SSE·Worker·GPU Embedding Workload의 기본 실행 방식으로 Fargate를 사용하지 않는다.

| 구분 | 실행 방향 | 이유 |
| --- | --- | --- |
| API·SSE·Worker·GPU Embedding Workload | Node 기반 실행 방식 | Pod 배치·확장, DaemonSet 도구, CNI·NetworkPolicy, GPU Node 정책을 함께 운영해야 한다. |
| 짧게 실행되고 종료되는 작업 | Fargate 병행 후보 | 전용 Node를 계속 유지하지 않아도 된다. 다만 기존 Node의 여유 자원과 Pod별 Fargate 비용을 비교한다. |

예를 들어 매일 정해진 시각에 실행 후 종료되는 집계·정산·일회성 후처리 작업은 Fargate Profile로 분리할 수 있다. 단순히 정기 작업이라는 이유만으로 선택하지 않고, 실행 시간·자원 요청량·기존 Node 여유 용량을 기준으로 판단한다.

</details>

<details>
<summary><strong>4.6. V3 Worker Node 운영 범위 정리</strong></summary>

V3는 Self-managed처럼 Worker Node 전체를 직접 운영하지 않고, Auto Mode처럼 Data Plane 전체를 AWS에 위임하지도 않는다. 반복적이고 표준화된 Node 생명주기 절차는 EKS에 맡기고, 서비스 특성에 따라 달라지는 실행·확장 기준은 Platform 팀이 관리한다.

| 운영 영역 | AWS·EKS가 담당 | Platform 팀이 담당 |
| --- | --- | --- |
| Control Plane | API Server·etcd의 고가용성, 장애 복구, 버전 관리 | Cluster 운영 정책과 접근 권한 |
| 기본 Worker Node 생명주기 | Managed Node Group의 ASG 생성, Node 등록, Rolling Update·Drain·교체 절차 | 인스턴스 유형, Node Group 구성, 최소·최대 용량, 업데이트 시작 시점 |
| Node 자동 확장 | EC2 생성 기반 제공 | 직접 설치한 Karpenter와 NodePool·EC2NodeClass 정책 |
| Node 내부·장애 분석 | EKS Optimized AMI 릴리스 제공 | Node 접근·진단·관측, 필요 시 Launch Template 확장 |
| Data Plane Add-on | EKS Add-on 관리 경로·호환 정보 제공 | CNI·NetworkPolicy 구현 방식, CoreDNS·Load Balancer Controller·Pod IAM의 설정·업데이트·장애 대응 |
| 단기 실행 작업 | Fargate 실행 환경 | Fargate 적용 대상과 비용 판단 |

Self-managed는 Node 등록·AMI 교체·업데이트·Drain 절차까지 팀이 직접 운영해야 하므로 현재 V3에 필요한 범위를 넘는다. 반대로 Auto Mode는 Node 내부, 확장 Controller, 핵심 Add-on 실행 기반까지 AWS 방식으로 고정하므로 향후 GPU·네트워크·보안·관측 요구를 유연하게 반영하기 어렵다.

따라서 V3는 **EKS Control Plane + Managed Node Group의 기본 용량 + 직접 운영하는 Karpenter의 탄력 확장**으로 운영한다. Fargate는 기본 실행 방식이 아니라, 기존 Node 여유 용량보다 Pod 단위 실행이 유리한 단발·단기 작업에만 조건부로 병행한다.

</details>

</details>

---

<a name="cni-network-policy-requirements"></a>

<details>
<summary><h2>5. CNI·NetworkPolicy</h2></summary>

**V3의 선택**

V3의 주 CNI는 **Cilium + AWS ENI IPAM**으로 운영한다.

Pod는 AWS ENI에서 받은 VPC Private IP를 사용한다. ALB가 Application Pod에 도달하는 Target 방식은 외부 Ingress 설계 단계에서 결정한다. Platform 팀은 Cilium 정책으로 Cluster 공통 Deny, Workload별 Allow, AI API의 RunPod 도메인 Egress 예외를 관리한다.

Worker Node에 분산된 API·SSE·AI·Worker Pod는 서로 다른 내부·외부 대상과 통신한다. 이 통신 경계를 먼저 정해야 필요한 연결만 허용할 수 있다.

따라서 CNI 후보를 비교하기 전에, **어떤 Pod가 어디에 연결되고 무엇을 차단할지**를 정리한다.

<details>
<summary><strong>5.1. Workload별 통신 요구사항</strong></summary>

| 구분 | Workload | 통신 설계에서 확인할 역할 |
| --- | --- | --- |
| 사용자 요청 | `resident-api`·`manager-api` | 사용자 요청을 처리하고 데이터 계층·비동기 작업으로 전달 |
| 실시간 연결 | `sse-connection` | 사용자 브라우저의 SSE 연결을 유지하고 Redis 이벤트를 전달 |
| 챗봇 비동기 처리 | AI 요청 Consumer | RabbitMQ의 Chat 요청 Queue를 소비해 AI 처리·응답 저장·실시간 이벤트 발행 |
| 챗봇 메시지 Broker | RabbitMQ StatefulSet | Chat 요청 Queue를 보관하고 Consumer에 전달하며, Replica 간 Queue 상태를 동기화 |
| AI 처리 | AI API·`embedding-service` | AI 요청 처리, GPU 벡터 생성, Qdrant·S3·RunPod 연동 |
| 문서 색인 | 색인 Worker | MySQL Outbox를 읽어 AI API에 색인 요청 |
| 정기 처리 | Batch Job·CronJob | 정해진 시각에 실행하고 완료 후 종료되는 작업 |

이 중 **MQ를 사용하는 흐름은 챗봇 요청**이다. 문서 색인과 정기 작업은 각각 Outbox Worker와 Job 실행 흐름으로 구분해 본다.

**외부 요청 진입 경로**

| 출발 | 대상 | 목적 |
| --- | --- | --- |
| Internet → ALB | `resident-api` | 입주민 API 요청 |
| Internet → ALB | `manager-api` | 관리자 API 요청 |
| 인증·온보딩 완료 사용자 브라우저 → ALB | `sse-connection` | 알림·AI 답변 이벤트 수신을 위한 SSE 연결 생성·유지 |

외부 ALB는 API와 SSE Workload에만 요청을 전달한다. Worker, AI API, `embedding-service`, RabbitMQ는 외부 Ingress 대상이 아니다.

**Workload별 허용 통신**

```text
사용자 브라우저 ── ALB ── resident-api · manager-api
       │
       └──── ALB ── sse-connection ◀── Redis Pub/Sub

resident-api ── MySQL에 사용자 메시지 저장
     │
     └── Chat 요청 Queue ── AI 요청 Consumer ── AI API ── embedding-service
                                           │ AI 응답 수신 후
                                           └── MySQL 응답 저장 · Redis Pub/Sub ── SSE

manager-api ── MySQL Outbox ── 색인 Worker ── AI API

Batch Job·CronJob ── 실행 목적에 필요한 MySQL·AI API 등
```

| 출발 Workload | 허용 대상 | 목적 |
| --- | --- | --- |
| `resident-api` | MySQL·Redis·S3·RabbitMQ | 서비스 데이터·캐시·파일 처리, 챗봇 작업 발행 |
| `manager-api` | MySQL·Redis·S3 | 관리자 기능과 문서 등록 처리 |
| `sse-connection` | Redis·사용자 브라우저 | Redis Pub/Sub 구독, SSE 이벤트 전달 |
| AI 요청 Consumer | RabbitMQ·AI API·MySQL·Redis | Chat 요청 소비, AI 처리 후 응답 저장·락 해제·SSE 이벤트 발행 |
| 색인 Worker | MySQL Outbox·AI API | 색인 대상 조회·재시도, AI API 색인 요청 |
| RabbitMQ StatefulSet | RabbitMQ Replica | Queue 상태 동기화·장애 시 Replica 복구 |
| AI API | `embedding-service`·Qdrant·S3·RunPod | 벡터 생성·검색/저장, 원본 문서·생성형 모델 연동 |
| Batch Job·CronJob | 작업별 MySQL·AI API 등 | 정기 집계·후처리 등 실행 목적에 필요한 통신 |

AI 요청 Consumer는 AI 응답을 받은 뒤 MySQL에 응답을 저장하고 Redis 락을 해제한 뒤 Redis Pub/Sub 이벤트를 발행한다. `sse-connection`은 이 이벤트를 구독해 사용자 브라우저에 전달한다. AI 요청 Consumer는 Qdrant·RunPod에 직접 접근하지 않는다.

</details>

<details>
<summary><strong>5.2. 네트워크 통제 범위</strong></summary>

앞에서는 V3 Workload별로 필요한 통신 경로를 확인하였다. 이제 이 경로를 기준으로 외부 요청, Pod 간 통신, 환경 간 통신, Cluster 밖 데이터 계층 접근을 어디까지 허용·차단할지 정한다.

이 통제 범위가 이후 CNI와 NetworkPolicy 구현 방식을 선택하는 기준이 된다.

**외부 요청 진입 통제**

인터넷에서 시작한 요청은 ALB를 통해 `resident-api`, `manager-api`, `sse-connection`에만 전달한다. AI API, `embedding-service`, RabbitMQ, Worker는 외부 Ingress 대상으로 두지 않는다.

**환경 Namespace 간 통제**

V3는 하나의 EKS Cluster 안에서 `dev`·`staging`·`prod` Namespace를 환경 경계로 사용한다. 이후 NetworkPolicy로 환경 사이 Pod 통신을 기본 차단한다. 환경별 Namespace는 배포 대상, Secret, 자원 상한, NetworkPolicy를 분리하는 기준이 된다.

| Namespace 구성 기준 | 장점 | V3 판단 |
| --- | --- | --- |
| 환경 기준 | 운영·검증·개발 환경의 배포·설정·통신을 독립적으로 관리 | `dev`·`staging`·`prod`로 사용 |
| 팀·기능 기준 | 팀별 RBAC·자원 상한·배포 권한을 단순하게 분리 | 현재는 사용하지 않음 |

현재 운영 역할은 다음과 같이 구분한다.

| 주체 | 담당 범위 |
| --- | --- |
| Platform 팀 | EKS Cluster·Node·CNI·NetworkPolicy·Add-on 운영, 운영 환경의 장애 분석과 변경 통제 |
| Backend·AI 팀 | Git 변경을 통한 Application 배포 요청, Grafana·로그를 통한 서비스 상태 확인 |
| 배포 도구 | 승인된 Git 설정을 환경별 Namespace에 반영 |

Backend·AI 팀은 운영 Cluster에 직접 접속해 Kubernetes Resource를 수정하는 운영 주체가 아니다. 따라서 팀별 Namespace를 미리 만들어 Kubernetes 권한·자원을 팀마다 나눌 필요는 없다.

V3는 환경 Namespace를 유지하고, 각 환경 안에서는 `resident-api`, RabbitMQ, AI API처럼 Workload별 NetworkPolicy를 적용한다. 팀별 독립 배포 권한이나 GPU·Secret의 별도 운영 경계가 필요해질 때 팀·기능별 Namespace를 추가로 검토한다.

Namespace 자체가 사람 또는 Pod의 접근 권한을 자동으로 차단하지는 않는다. 운영자·배포 도구·Controller의 Kubernetes API 권한은 RBAC으로, Pod 사이 실제 통신은 NetworkPolicy로 각각 제한한다.

</details>

<details>
<summary><strong>5.3. CNI 후보 비교</strong></summary>

CNI는 Pod 생성 시 Pod IP와 네트워크 경로를 구성하는 Kubernetes 네트워크 플러그인이다. 앞에서 정한 통신 경계를 실제로 적용하려면, Pod IP·Node 간 전달 경로·NetworkPolicy를 어떤 방식으로 구성할지 결정해야 한다.

> **관련 개념**
>
> Pod별 네트워크 네임스페이스, `eth0`·`veth`, Pod IP가 Node·VPC와 연결되는 경로는 [CNI: Pod IP와 네트워크 경로 구성](https://github.com/100-hours-a-week/KTB4-19th-wiki/wiki/Kubernetes-%EC%9A%B4%EC%98%81-%EA%B8%B0%EB%B0%98-%EA%B0%9C%EB%85%90-%EC%A0%95%EB%A6%AC#cni-pod-network-path)에 정리하였다.

**V3에서 고려할 점**

V3는 AWS EKS·VPC 안에서 Application Pod를 운영한다. On-premise·Multi-cloud로 동일한 Pod 네트워크를 옮겨야 한다는 요구는 현재 없다. 따라서 CNI 후보를 비교할 때는 기능 수보다, 이미 정한 통신 경계와 외부 호출 기준을 어떤 방식으로 적용할 수 있는지가 중요하다.

Backend·AI 팀은 운영 Cluster에 직접 접속해 정책을 수정하지 않는다. 각 Workload에 필요한 연결을 Git으로 제안하면, Platform 팀이 공통 경계와 함께 검토·승인해 반영한다. 이때 모든 팀에 공통인 기준과 Application별 예외를 분리한다.

| 정책 범위 | V3 정책 | 필요한 이유 | 관리 방식 |
| --- | --- | --- | --- |
| 환경 경계 | `dev`·`staging`·`prod` Namespace 사이 Pod 통신 기본 차단 | 검증 환경의 호출·설정이 운영 환경으로 섞이는 것을 방지 | Platform 공통 정책 |
| 내부 Workload | API·Consumer·AI API·RabbitMQ 사이에 필요한 Label·Namespace·TCP/UDP 포트 통신만 Allow | 오배포 또는 Pod 침해 시 다른 Workload·데이터 계층으로 영향이 확산되는 범위를 줄임 | Application 요구를 Platform 팀이 검토·반영 |
| 공통 외부 Egress | Application Pod의 일반 Internet Egress 기본 차단 | 의도하지 않은 외부 의존성, 자격 증명·데이터 유출 경로, 임의 API 호출을 줄임 | Platform 공통 정책 |
| AI 외부 호출 예외 | AI API만 `api.runpod.ai:443`으로 생성형 모델 요청 허용 | RunPod 호출은 AI API에 필요하지만, `resident-api`·Consumer 등 다른 Workload에는 해당 권한이 필요하지 않음 | AI 요구를 Platform 팀이 승인·반영 |
| AWS 데이터 계층 | MySQL·Redis·Qdrant·S3 접근을 역할별로 제한 | NetworkPolicy만으로는 충분하지 않으므로 Security Group·NAT·IAM을 함께 적용 | Platform·Application 책임 분리 |
| Node 확장 | Karpenter가 CPU·GPU Node를 추가해도 같은 Pod IP·정책 기준을 자동 적용 | Node가 늘어날 때 예외 경로나 무정책 Pod가 생기지 않도록 함 | CNI·NodePool 공통 설정 |

표의 내부 Workload 통신은 Kubernetes 표준 L3/L4 `NetworkPolicy`로 표현할 수 있다.

후보 간 핵심 차이는 Platform 공통 차단 정책을 적용할 수 있는지, AI API만 `api.runpod.ai:443`으로 나가도록 도메인 기준 Egress 예외를 둘 수 있는지다.

Security Group·Route Table·NAT·IAM은 VPC와 AWS 리소스 경계를 계속 통제한다. CNI는 이 구조를 바꾸는 것이 아니라, Cluster 안 Pod 통신과 Workload별 Egress 정책을 어떤 방식으로 적용할지 결정한다.

**Amazon VPC CNI**

Amazon VPC CNI는 EKS의 기본 CNI다. Pod에 별도 Overlay 대역을 만들지 않고, VPC Private IP를 그대로 할당해 AWS VPC 네트워크 안에서 Pod를 구성한다.

| 구분 | Amazon VPC CNI의 특징 | V3에서의 의미 |
| --- | --- | --- |
| Pod IP | Node ENI의 Secondary IP 또는 Prefix IP를 Pod에 할당 | Pod가 VPC에서 라우팅 가능한 Private IP를 사용 |
| Node 간 통신 | Pod IP를 목적지로 VPC 네트워크를 통해 전달 | 별도 Overlay·BGP 경로를 구성하지 않아도 다른 Node의 Pod와 통신 |
| ALB 연결 | Ingress에서 Pod IP를 Target으로 등록할 수 있음 | 외부 ALB가 `resident-api`·`manager-api`·`sse-connection` Pod에 직접 전달하는 구성을 선택할 수 있음 |
| 정책 | EKS의 Kubernetes `NetworkPolicy` 적용 기능을 활성화하면 `aws-network-policy-agent`가 eBPF로 Label·Namespace·TCP/UDP 포트 기준 L3/L4 정책 적용 | API·Consumer·AI API·RabbitMQ 사이의 현재 통신 경계를 표현 가능 |
| Node 추가 | 새 Node마다 `aws-node`가 Pod IP를 준비 | Karpenter가 CPU·GPU Node를 추가해도 같은 VPC IP·정책 기준을 적용 |

각 Worker Node의 `aws-node` DaemonSet 안의 `ipamd`가 Node ENI에 Secondary IP 또는 Prefix IP를 확보하고, 그중 Pod에 사용할 IP를 할당한다. CNI plugin은 할당된 IP를 Pod의 `eth0`·`veth`와 라우팅에 연결한다. 이 때문에 Pod 수는 Subnet의 남은 IP와 EC2 인스턴스별 ENI·IP 한도의 영향을 받는다.

> **세부 동작 정리**
>
> `aws-node`·`ipamd`가 ENI Secondary IP·Prefix IP를 확보하는 과정, Prefix delegation, 다른 Node의 Pod IP까지 VPC가 라우팅하는 세부 구조는 [Amazon VPC CNI](https://github.com/100-hours-a-week/KTB4-19th-wiki/wiki/Kubernetes-%EC%9A%B4%EC%98%81-%EA%B8%B0%EB%B0%98-%EA%B0%9C%EB%85%90-%EC%A0%95%EB%A6%AC#amazon-vpc-cni)에 정리하였다.

Amazon VPC CNI는 VPC Private IP·Karpenter 연동을 가장 단순하게 유지한다. Pod IP를 ALB Target으로 직접 등록하는 구성도 가능하다. EKS NetworkPolicy 기능을 활성화하면 표준 Kubernetes `NetworkPolicy`로 Label·Namespace·TCP/UDP 포트 기준의 내부 L3/L4 통신을 제한할 수 있다.

다만 정책 기준은 IP·CIDR·포트다. `api.runpod.ai`처럼 IP가 바뀔 수 있는 외부 도메인만 AI API에 허용하는 정책은 기본 기능으로 표현하기 어렵다. 이를 적용하려면 고정 IP 관리, Egress Proxy, Firewall 같은 별도 구성이 필요하다.

**Calico**

Calico는 자체 `IPPool`과 BGP·VXLAN·IP-in-IP 전달 방식을 사용하는 주 CNI로 구성할 수 있다. 그러나 V3는 VPC Private IP를 유지하려 하므로, 현실적인 비교 대상은 Amazon VPC CNI가 Pod IP를 맡고 Calico가 정책만 적용하는 구성이다.

| 구분 | Calico의 특징 | V3에서 확인할 점 |
| --- | --- | --- |
| Pod IP·ALB | 정책 전용 구성에서는 Amazon VPC CNI의 VPC Private IP를 그대로 사용 | 기존 AWS 네트워크 구조를 유지하고, ALB Target 방식은 별도 결정 |
| 공통 정책 | `GlobalNetworkPolicy`, 명시적 `Deny`, `Tier`·`order` 제공 | Platform 팀이 환경 경계·기본 차단 정책을 우선순위로 관리 가능 |
| 내부 통신 | Kubernetes `NetworkPolicy`와 Calico 정책으로 Label·Namespace·TCP/UDP 포트 통제 | V3의 API·Consumer·AI API·RabbitMQ 내부 경계 표현 가능 |
| 외부 Egress | Calico Open Source 정책은 IP·CIDR 중심 | RunPod처럼 IP가 고정되지 않은 외부 도메인은 정책만으로 제한하기 어려움 |
| 운영 방식 | Amazon VPC CNI와 Calico 정책 엔진을 함께 운영 | EKS VPC CNI NetworkPolicy 기능과 Calico 정책 엔진을 중복 활성화하지 않도록 구성 선택 필요 |

Calico 정책 전용 구성은 Platform 공통 차단 정책에는 적합하다. 하지만 Calico Open Source만으로는 AI API의 `api.runpod.ai` 호출을 도메인 기준으로 제한할 수 없다. 이를 위해서는 외부 Firewall·Egress Proxy·고정 IP 관리 또는 Calico Enterprise·Cloud 기능을 별도로 검토해야 한다.

> **세부 동작 정리**
>
> `IPPool` IP 할당, Felix의 라우팅·정책 적용, BGP·VXLAN·IP-in-IP 전달 방식, Calico 정책과 `iptables`·eBPF 데이터플레인 동작은 [Calico](https://github.com/100-hours-a-week/KTB4-19th-wiki/wiki/Kubernetes-%EC%9A%B4%EC%98%81-%EA%B8%B0%EB%B0%98-%EA%B0%9C%EB%85%90-%EC%A0%95%EB%A6%AC#calico-overview)에 정리하였다.

**Cilium**

Cilium은 eBPF를 중심으로 Pod 네트워크·정책·Service 처리를 구성할 수 있는 CNI다. Pod IP는 AWS ENI에서 가져와 VPC Private IP를 사용할 수도 있고, Cilium 자체 Pod CIDR에서 할당할 수도 있다. V3에서는 AWS VPC Private IP 구조를 유지하기 위해 **Cilium 주 CNI + AWS ENI IPAM** 구성을 후보로 본다.

| 구분 | Cilium의 특징 | V3에서 확인할 점 |
| --- | --- | --- |
| Pod IP | AWS ENI IPAM을 쓰면 VPC Private IP를 할당. Cluster Pool IPAM을 쓰면 Cilium 자체 Pod CIDR에서 할당 | AWS VPC Private IP 구조를 유지하려면 AWS ENI IPAM이 자연스러움. 자체 Pod CIDR을 쓸 이유가 있는지 확인 필요 |
| Node 간 통신 | AWS ENI IPAM은 VPC 라우팅 사용. Cluster Pool은 Native Routing 또는 VXLAN·Geneve Overlay 선택 | 자체 Pod CIDR을 쓰면 VPC Route·BGP 또는 Overlay 전달 방식까지 함께 설계해야 함 |
| 정책 | Kubernetes `NetworkPolicy`와 Cilium 전용 정책을 함께 적용 | 현재 필요한 Label·Namespace·TCP/UDP L3/L4 통제 가능. `ingressDeny`·`egressDeny` 같은 명시적 L3/L4 차단도 사용 가능 |
| 공통 정책 | `CiliumClusterwideNetworkPolicy`, 명시적 `Deny` 정책 지원 | Platform 팀이 환경 경계·일반 Internet Egress 기본 차단을 Cluster 공통 기준으로 적용 가능 |
| 외부 Egress | `toFQDNs` 도메인 기반 Egress 정책 지원 | AI API만 `api.runpod.ai:443`의 DNS 응답 IP로 통신하도록 제한 가능 |
| 데이터플레인·관측 | eBPF가 Pod 정책을 적용하고, 선택적으로 Service Endpoint 선택까지 처리. Hubble로 Pod 간 허용·차단 흐름을 수집 가능 | Service 처리 대체와 Hubble은 선택 기능이며, 초기 도입의 필수 범위로 두지 않음 |

AWS ENI IPAM을 선택하면 Cilium도 Amazon VPC CNI처럼 Pod에 VPC Private IP를 사용한다. 따라서 다른 Node의 Pod에 VPC 경로로 전달할 수 있고, ALB가 Pod IP를 Target으로 등록하는 구성도 유지할 수 있다. 다만 이 경우에도 Amazon VPC CNI와 Cilium을 함께 주 CNI로 사용하는 것이 아니라, **Cilium이 Pod IP 할당과 eBPF 데이터플레인을 함께 담당하는 주 CNI**가 된다.

반대로 Cluster Pool IPAM을 선택하면 Pod IP가 VPC와 별도 대역이 된다. 이때는 Underlay가 Pod CIDR 경로를 알도록 Native Routing을 구성하거나, VXLAN·Geneve로 Pod 패킷을 Node IP 사이 UDP 터널에 담아 전달해야 한다. Karpenter가 새 CPU·GPU Node를 만들 때도 `cilium-agent`가 새 Node에 Pod IP·정책·전달 경로를 준비한다.

`toFQDNs` 정책은 Pod가 CoreDNS를 통해 조회한 도메인 응답 IP를 바탕으로 적용된다. 따라서 AI API는 DNS 질의와 `api.runpod.ai:443`만 허용하고, 다른 Application Workload는 RunPod을 포함한 일반 Internet Egress를 허용하지 않는 방식으로 구성할 수 있다. HTTP Method·Path 같은 L7 정책과 `kube-proxy` 대체는 현재 요구사항이 아니므로 초기 범위에서 제외한다.

> **세부 동작 정리**
>
> AWS ENI·Cluster Pool IPAM의 Pod IP 할당, Native Routing·VXLAN·Geneve 전달 방식은 [Cilium 기본 구성·Pod IP 할당](https://github.com/100-hours-a-week/KTB4-19th-wiki/wiki/Kubernetes-%EC%9A%B4%EC%98%81-%EA%B8%B0%EB%B0%98-%EA%B0%9C%EB%85%90-%EC%A0%95%EB%A6%AC#cilium-basics)과 [Cilium Node 간 Pod 통신](https://github.com/100-hours-a-week/KTB4-19th-wiki/wiki/Kubernetes-%EC%9A%B4%EC%98%81-%EA%B8%B0%EB%B0%98-%EA%B0%9C%EB%85%90-%EC%A0%95%EB%A6%AC#cilium-routing)에 정리하였다.
>
> Cilium 전용 정책, Envoy·DNS Proxy, eBPF 프로그램·BPF 맵이 패킷을 처리하는 흐름은 [Cilium NetworkPolicy](https://github.com/100-hours-a-week/KTB4-19th-wiki/wiki/Kubernetes-%EC%9A%B4%EC%98%81-%EA%B8%B0%EB%B0%98-%EA%B0%9C%EB%85%90-%EC%A0%95%EB%A6%AC#cilium-network-policy)와 [Cilium eBPF 데이터플레인](https://github.com/100-hours-a-week/KTB4-19th-wiki/wiki/Kubernetes-%EC%9A%B4%EC%98%81-%EA%B8%B0%EB%B0%98-%EA%B0%9C%EB%85%90-%EC%A0%95%EB%A6%AC#cilium-ebpf-dataplane)에 정리하였다.

**후보 비교와 선택 근거**

V3의 CNI 선택에서는 다음 두 가지를 함께 비교한다.

- **Pod IP·전달 경로**: VPC Private IP·VPC 라우팅을 유지할지, 별도 Pod CIDR과 Route·Overlay를 운영할지
- **정책 기능**: Platform 공통 차단과 AI API의 RunPod 도메인 Egress 예외를 표현할 수 있는지

V3는 기존 AWS VPC 안에서 EKS를 운영하며, ALB·Security Group·NAT·S3와 Cluster 밖 MySQL·Redis·Qdrant에 연결한다. On-premise 또는 Multi-cloud로 Pod 네트워크를 이전해야 하는 요구는 현재 없다.

따라서 Pod도 VPC Private IP를 사용하고 Node 간 Pod 통신은 VPC 라우팅을 사용한다. ALB가 Application Pod에 도달하는 Target 방식은 외부 Ingress 설계에서 비교한다. 별도 Pod CIDR의 Route·Overlay를 추가로 운영하지 않는 방향을 기준으로 후보를 비교한다.

| 후보 구성 | Pod IP·Node 간 전달 | Platform 공통 정책 | AI API → RunPod 예외 |
| --- | --- | --- | --- |
| Amazon VPC CNI + EKS NetworkPolicy | VPC Private IP·VPC 라우팅 | Kubernetes 표준 정책 범위 | 기본 제공 안 함 |
| Amazon VPC CNI + Calico 정책 전용 | VPC Private IP·VPC 라우팅 | `GlobalNetworkPolicy`·`Deny`·`Tier` 가능 | Calico Open Source는 지원 안 함 |
| Cilium 주 CNI + AWS ENI IPAM | VPC Private IP·VPC 라우팅 | Cluster 범위 정책·명시적 `Deny` 가능 | `toFQDNs`로 가능 |

**별도 Pod CIDR 주 CNI를 선택하지 않은 이유**

Calico `IPPool` 또는 Cilium Cluster Pool IPAM을 주 CNI로 사용하면 Pod가 VPC와 별도 CIDR을 사용한다. 이 경우 VPC가 Pod IP에 도달하도록 Route·BGP 또는 Overlay 전달 방식을 추가로 운영해야 한다. V3는 AWS VPC Private IP 구조를 유지하므로, 이 추가 구성이 필요한 상황으로 보지 않는다.

Cilium은 Amazon VPC CNI의 `aws-node`·`ipamd`를 함께 사용하지 않는다. Cilium이 AWS ENI에서 VPC Private IP를 확보·Pod에 할당하고, Platform 공통 Deny·Workload별 Allow·AI API의 RunPod 도메인 Egress 예외를 같은 정책 체계에서 관리한다.

이 선택은 eBPF 자체의 성능을 이유로 한 것이 아니다. API·Consumer·AI API·RabbitMQ의 내부 통신 경계, 일반 Internet Egress 기본 차단, AI API만의 RunPod 예외를 Workload Label 기준으로 함께 통제하기 위한 선택이다.

**Cilium 운영 범위와 단계적 도입**

| 담당 | 운영 범위 |
| --- | --- |
| AWS·EKS | VPC·Subnet·ENI·Security Group·NAT, Managed Node Group의 Node 생명주기 |
| Platform 팀 | Cilium 설치·업데이트, CNI 권한·IPAM, 공통 NetworkPolicy 기준 |
| Application 팀 | 필요한 Pod 통신과 외부 호출 예외를 Git으로 제안 |

정책은 GitOps 승인 흐름으로 반영한다.

```text
정책 YAML 수정 → Pull Request → Platform 검토·승인 → merge → Argo CD 반영
```

초기에는 Pod IP 할당과 ALB·Karpenter 연동을 확인한 뒤, 내부 L3/L4 Allow 정책, Cluster 공통 Deny 정책, RunPod 도메인 Egress 예외 순서로 적용한다.

</details>

</details>

---

<a name="external-ingress-routing"></a>

<details>
<summary><h2>6. 외부 요청 진입과 라우팅 구조</h2></summary>

앞에서는 Cluster 안 Pod의 통신 경계와 CNI를 정했다. 이제 Internet에서 들어오는 HTTP·HTTPS 요청을 어디에서 수신하고, API·SSE Workload까지 어떤 계층이 라우팅할지 결정한다.

**V3의 선택**

| 구분 | V3 구성 |
| --- | --- |
| 외부 HTTP·HTTPS 진입점 | AWS ALB |
| ALB 라우팅 규칙 선언 | `Ingress` + AWS Load Balancer Controller |
| 공개 Application Service | `ClusterIP` |
| ALB Target | Ready Pod IP를 등록하는 IP Target |

```text
설정 반영 경로
Ingress YAML → AWS Load Balancer Controller → ALB Listener·Host·Path Rule

실제 요청 경로
Internet → ALB → API·SSE Pod IP
```

ALB는 외부 HTTP·HTTPS 라우팅과 Health Check를 맡고, Application은 사용자 인증·인가와 API 기능을 계속 처리한다. 아래에서는 이 구성을 선택한 근거를 정리한다.

<details>
<summary><strong>6.1. 외부 요청 진입 계층 선정</strong></summary>

먼저 외부 진입 계층에 필요한 범위를 정리한다.

| V3 외부 진입 요구 | 의미 |
| --- | --- |
| API·SSE 공개 | `resident-api`, `manager-api`, `sse-connection`만 Internet에서 접근 |
| HTTP·HTTPS 라우팅 | Host·Path 기준으로 세 Workload 분기 |
| SSE 연결 유지 | 장시간 HTTP 연결을 API 요청과 분리해 전달 |
| Application 책임 유지 | 사용자 인증·인가와 API 기능·버전 동작은 Application에서, 기능별 Rate Limit 상태·카운터는 Redis에서 처리 |
| 내부 구성요소 비공개 | RabbitMQ·AI API·Embedding·Consumer는 Internet 요청 대상으로 노출하지 않음 |

외부 진입 계층의 책임은 다음처럼 나눈다. 외부 파트너별 API Key·Usage Plan처럼 API 소비자 단위의 정책은 현재 요구사항에 없다.

| 책임 | 담당 |
| --- | --- |
| HTTP·HTTPS 수신, Host·Path 라우팅, Health Check | ALB |
| 사용자 인증·인가, API 기능·버전 동작 | Application |
| 기능별 Rate Limit 상태·카운터 | Redis |
| 외부 API 소비자별 API Key·Usage Plan·호출 한도 | 현재 요구 없음 |

| 외부 진입 구조 | 요청 경로 | 현재 판단 |
| --- | --- | --- |
| **ALB 직접 라우팅** | Internet → ALB → Application 대상 | Host·Path 분기·SSE 연결·Health Check를 충족. 기존 운영 경험도 있어 선택 |
| NLB + NGINX·Traefik | Internet → NLB → 프록시 Pod → Application 대상 | NLB는 L4 전달만 담당하므로 별도 L7 프록시 운영이 필요 |
| ALB + NGINX·Traefik | Internet → ALB → 프록시 Pod → Application 대상 | 현재 ALB가 충족하는 라우팅 외에 중앙 프록시 정책 요구가 없음 |
| API Gateway + 내부 연결 | Internet → API Gateway → 내부 대상 | 외부 API 소비자별 API Key·Usage Plan·호출량 제한을 앞단에서 관리할 때 적합. 현재는 외부 소비자 정책 요구가 없어 제외 |

ALB는 다중 AZ에서 요청을 분산하고 Health Check 결과에 따라 비정상 Application 대상을 제외한다. V3는 ALB에 외부 L7 라우팅과 가용성 확인을 맡기고, 사용자·기능 정책은 기존처럼 Application·Redis가 책임진다. 따라서 별도 프록시 계층이나 API 관리 계층은 추가하지 않는다.

> **결정**
>
> V3의 외부 HTTP·HTTPS 진입점은 AWS ALB로 한다. ALB에는 API·관리자 API·SSE의 Host·Path 라우팅과 Health Check를 맡기고, 사용자 인증·인가와 기능별 Rate Limit은 Application·Redis가 계속 책임진다. 별도 프록시 계층이나 API Gateway는 두지 않는다.

</details>

<details>
<summary><strong>6.2. ALB 라우팅 규칙 선언 방식</strong></summary>

ALB를 선택했더라도 Kubernetes에서 Host·Path와 Service 연결 규칙을 선언해야 한다. 후보는 Kubernetes의 `Ingress`와 `Gateway API`다. 두 방식 모두 AWS Load Balancer Controller가 읽어 같은 ALB의 Listener·Rule을 생성하므로, 실제 요청 경로나 이후 Target 방식이 달라지는 선택은 아니다.

```text
Ingress 또는 Gateway API YAML
        ↓
AWS Load Balancer Controller
        ↓
Service 참조·EndpointSlice 확인
        ↓
AWS ALB Listener·Host·Path Rule·Target Group 구성

실제 요청
Internet → ALB → Ready Pod IP
```

| 구분 | Ingress | Gateway API |
| --- | --- | --- |
| 규칙 구성 | `Ingress` 객체에 Host·Path → Service 규칙 작성 | `Gateway`에 외부 입구, `HTTPRoute`에 Host·Path → Service 규칙 작성 |
| 구현체 선택 | `ingressClassName`으로 AWS Load Balancer Controller 선택 | `GatewayClass`로 AWS Load Balancer Controller 선택 |
| Route 분리 | 여러 Ingress 객체로 분리 가능 | 여러 `HTTPRoute`로 분리 가능 |
| 분리 구조 | 공통 ALB 설정과 Route 규칙을 Ingress·Controller 설정으로 관리 | 공통 입구와 Route의 역할을 API 객체로 명시적으로 분리 |
| 적합한 상황 | 하나의 운영 주체가 비교적 적은 외부 Route를 관리 | 여러 팀·Namespace가 공통 입구 아래에서 각자 Route를 관리하거나, 가중치 기반 트래픽 분할이 필요한 경우 |

V3에서는 Platform 팀이 ALB와 외부 Route를 일원화해 관리한다. 현재 공개 Route도 `resident-api`, `manager-api`, `sse-connection` 세 개이며, 팀별 Route 직접 운영이나 가중치 기반 배포 요구는 없다. Ingress도 여러 객체로 분리하고 RBAC·GitOps 승인으로 변경 권한을 통제할 수 있으므로, Gateway API의 역할 분리 구조가 현재 필수는 아니다.

> **결정**
>
> V3는 `Ingress + AWS Load Balancer Controller`로 ALB 라우팅 규칙을 선언한다. `public-ingress`에서 API·관리자 API·SSE의 Host·Path → Service 규칙을 관리한다.
>
> 향후 여러 Application 팀이 외부 Route를 독립적으로 운영하거나, 가중치 기반 트래픽 분할이 필요해지면 Gateway API 전환을 다시 검토한다. ALB가 Application Pod에 도달하는 Target 방식과 Service type은 다음 단계에서 결정한다.

</details>

<details>
<summary><strong>6.3. ALB Target 방식</strong></summary>

Ingress 규칙이 ALB의 Host·Path 라우팅을 정한다면, Target 방식은 ALB가 최종적으로 어느 주소에 요청을 보낼지를 정한다. 선택지는 Pod IP를 직접 Target으로 등록하는 **IP Target**과 Worker Node의 NodePort를 Target으로 등록하는 **Instance Target**이다.

| 구분 | IP Target | Instance Target |
| --- | --- | --- |
| ALB Target Group 등록 대상 | Ready Pod의 IP·Application Port | Worker Node의 IP·NodePort |
| Service type | 일반적으로 `ClusterIP` | `NodePort` |
| 요청 경로 | ALB → Pod IP | ALB → Worker Node:NodePort → `kube-proxy` → Pod IP |
| Pod 선택 | Load Balancer Controller가 `EndpointSlice`를 보고 Ready Pod IP를 Target Group에 등록 | `kube-proxy`가 `EndpointSlice`를 보고 Ready Pod를 선택 |
| 적합한 환경 | Pod IP가 VPC에서 직접 도달 가능한 환경 | Pod가 별도 CIDR·Overlay를 사용하거나, ALB가 Pod IP까지 직접 도달하기 어려운 환경 |

`ClusterIP`는 IP Target과 별개로 Cluster 내부 Service 통신에 사용한다. 외부 ALB 요청은 IP Target 방식으로 Ready Pod IP에 직접 전달한다.

V3의 Cilium AWS ENI IPAM 구성에서는 Pod가 VPC Private IP를 사용하므로 두 방식 모두 구성할 수 있다. 다만 API·SSE Pod를 ALB Target Group에서 Ready Pod 단위로 관리하고, Worker Node의 NodePort를 추가로 열지 않기 위해 IP Target을 사용한다.

> **결정**
>
> V3의 외부 ALB는 **IP Target**을 사용하고, 공개 Application Service는 `ClusterIP`로 정의한다.
>
> AWS Load Balancer Controller가 `EndpointSlice`의 Ready Pod IP·Port를 ALB Target Group에 등록한다. ALB는 Pod IP로 직접 요청을 전달하고, Cluster 내부 통신은 기존처럼 Service 이름·ClusterIP를 사용한다.
>
> 구현 시에는 ALB Health Check 경로와 ALB Security Group에서 Pod IP·Application Port로의 Ingress 허용 범위를 함께 설정한다.

</details>

</details>

---

<a name="iam-rbac-boundary"></a>
<details>
<summary><h2>7. IAM·RBAC 권한 경계</h2></summary>

앞에서는 Internet 요청이 ALB를 거쳐 Application Pod에 도달하는 경로를 정했다. 이제 Platform 운영자·배포 도구·Controller·Application Pod가 Cluster와 AWS 리소스를 어느 범위까지 조작할 수 있는지 구분한다.

<details>
<summary><strong>7.1. V3 권한을 나누는 기준</strong></summary>

EKS에서는 AWS IAM과 Kubernetes 권한이 이어지지만, 하나의 권한 체계로 모두 처리하지 않는다. 이후 비교와 설계는 접근 대상에 따라 다음 세 경계로 나눈다.

| 권한 경계 | 권한이 필요한 주체 | 대상 | 이후 확인할 내용 |
| --- | --- | --- | --- |
| Cluster 진입 | Platform 운영자·외부 운영 도구 | EKS Kubernetes API | 어떤 IAM 주체가 Cluster에 인증·접근할 수 있는가 |
| Kubernetes 리소스 조작 | 배포 도구·Controller·필요한 운영 Pod | Pod·Deployment·Service·Secret 등 Kubernetes 리소스 | 어느 Namespace의 어떤 리소스를 조회·생성·수정할 수 있는가 |
| AWS 리소스 호출 | AWS API 호출이 필요한 Controller·Workload Pod | ALB·EC2·EBS·S3 등 AWS 리소스 | 어떤 Pod가 어떤 AWS API를 호출할 수 있는가 |

Pod 사이의 실제 네트워크 연결 허용·차단은 별도 문제다. `resident-api`와 RabbitMQ처럼 어떤 Pod가 어느 Pod·외부 대상에 통신할 수 있는지는 5장에서 정한 CNI·NetworkPolicy·Security Group으로 통제한다.

</details>

<details>
<summary><strong>7.2. EKS Cluster 접근 권한</strong></summary>

EKS Cluster에 직접 접근하려면 IAM 주체를 Kubernetes API의 인증 대상으로 등록해야 한다. 기존에는 `aws-auth` ConfigMap으로 IAM Role·User를 Kubernetes 사용자·그룹에 매핑했으며, EKS는 이를 대체할 Access Entry를 제공한다.

**V3의 선택**

V3는 새 EKS Cluster를 `API` 인증 모드로 구성하고, `aws-auth` ConfigMap을 사용하지 않는다. Platform 운영자의 Cluster 접근은 **EKS Access Entry**로 관리한다. Access Entry는 IAM 주체가 EKS Kubernetes API에 들어올 수 있는지를 관리한다.

| 구분 | `aws-auth` ConfigMap | EKS Access Entry |
| --- | --- | --- |
| 관리 위치 | Cluster 안 Kubernetes ConfigMap | EKS API |
| IAM 주체 등록 | ConfigMap의 Role·User 매핑 수정 | IAM Principal별 Access Entry 생성 |
| 변경·감사 경로 | Kubernetes 리소스 변경 이력 중심 | AWS API·IaC·CloudTrail 기반 관리 가능 |
| 이후 Kubernetes 권한 연결 | Kubernetes Group과 RBAC 사용 | EKS Access Policy 또는 Kubernetes Group·RBAC 사용 |

**선택 근거**

- Platform 운영자의 IAM Role별 Cluster 접근 권한을 EKS API·Terraform 등 AWS 관리 경로에서 생성·회수할 수 있다.
- Cluster 내부 `aws-auth` ConfigMap에 운영자 Role 매핑을 별도로 유지·수정하지 않아도 된다.
- IAM Role별 접근 설정과 변경 이력을 CloudTrail·IaC 흐름으로 남길 수 있다.

V3의 일반 배포와 Application 변경은 Git과 Argo CD로 처리한다. 따라서 모든 개발자·CI가 EKS API에 직접 접근할 필요는 없다. 직접 접근 대상은 장애 대응과 Cluster 운영을 수행하는 Platform 운영자로 제한한다.

| 주체 | EKS Kubernetes API 직접 접근 | 역할 |
| --- | --- | --- |
| Platform 운영자 | 허용 | 관리용 EC2를 경유해 `kubectl`·`helm`으로 Cluster 운영·장애 대응 |
| Argo CD | 별도 Access Entry 없음 | Cluster 내부 ServiceAccount 권한으로 승인된 Git 상태 반영 |
| CI | 허용하지 않음 | Image Build·ECR Push·Git 배포 설정 변경 |
| Backend·AI 팀 | 허용하지 않음 | Git PR·관측 도구를 통한 배포 요청·상태 확인 |

</details>

<details>
<summary><strong>7.3. Kubernetes 리소스 권한</strong></summary>

Platform 운영자는 Kubernetes Group으로, Cluster 내부 Controller는 전용 ServiceAccount로 RBAC 권한을 받는다. 일반 Application Pod에는 Kubernetes API 권한을 주지 않는다.

#### 1. Platform 운영자 권한

Platform 운영자는 7.2에서 만든 Access Entry로 Cluster에 들어온다. 이후 Kubernetes API에서 무엇을 할 수 있는지는 EKS Access Policy 또는 Kubernetes Group + RBAC으로 정한다. 두 방식의 차이는 **입장 권한이 아니라, 입장 후 Kubernetes 리소스 권한을 정의하는 방식**이다.

| 구분 | EKS Access Policy | Kubernetes Group + RBAC |
| --- | --- | --- |
| 권한 부여 방식 | Access Entry에 AWS 제공 Policy를 연결 | Access Entry에 Group 이름을 연결하고, 그 Group에 RBAC을 연결 |
| 권한 내용 | `View`·`Edit`·`Admin`·`ClusterAdmin` 같은 고정 묶음 | `Role`·`ClusterRole`에 필요한 리소스와 작업을 직접 작성 |
| 조정 범위 | Cluster 또는 Namespace 범위만 지정. Policy 내부 규칙은 수정 불가 | Cluster·Namespace·API 리소스·`get`·`list`·`watch`·`create`·`update`·`delete` 등 작업 단위로 지정 |
| 예시 | `prod` Namespace의 일반 리소스 전체 `Edit` | Karpenter `NodePool` 수정은 허용, Application Secret·RoleBinding 수정은 제외 |
| 적합한 경우 | 표준 관리자·조회 권한을 빠르게 부여할 때 | Platform 운영 기준에 맞는 최소 권한을 직접 정의할 때 |

**V3의 선택**

V3는 Access Entry에 Kubernetes Group을 연결하고, **Kubernetes RBAC**으로 Platform 운영자 권한을 관리한다.

- 상태 조회와 일반 운영 권한은 필요에 따라 분리한다.
- Secret·RBAC 변경·Cluster 전체 복구처럼 영향이 큰 권한은 평상시 권한과 분리한다.

AWS의 고정된 `View`·`Edit`·`Admin` 묶음 대신, Platform 운영 역할이 커질 때 Group과 RoleBinding 단위로 권한 범위를 조정한다.

#### 2. Cluster 내부 Controller 권한

Argo CD·Karpenter·Cilium·Load Balancer Controller는 Cluster 안 Pod로 실행된다. Access Entry를 사용하지 않고, 각 구성요소의 전용 ServiceAccount에 필요한 RBAC만 연결한다.

| 주체 | 권한 범위 원칙 |
| --- | --- |
| Argo CD | 승인된 Git 상태를 대상 Namespace에 반영하는 권한 |
| Karpenter·Cilium·Load Balancer Controller 등 | 각 Controller가 감시·생성·수정해야 하는 리소스만 허용 |

#### 3. 일반 Application Pod

`resident-api`·AI 요청 Consumer처럼 Kubernetes 리소스를 관리하지 않는 Pod에는 RoleBinding을 만들지 않는다. ServiceAccount Token 자동 마운트도 비활성화한다.


</details>

<details>
<summary><strong>7.4. Pod의 AWS 리소스 접근 권한</strong></summary>

7.3의 RBAC은 Pod가 Kubernetes API의 Deployment·Service·Secret을 조작할 수 있는지를 정한다. 반면 Cilium·Karpenter·Load Balancer Controller·AI API처럼 AWS API를 호출하는 Pod에는 IAM Role을 별도로 연결해야 한다.

#### V3에서 필요한 조건

| 조건 | V3 상황 | 권한 부여 방식에 필요한 의미 |
| --- | --- | --- |
| 기본 실행 환경 | Managed Node Group·Karpenter의 Linux EC2 Node | IRSA와 Pod Identity 모두 사용 가능 |
| Fargate | 단기 작업 등에 필요할 때만 병행 검토 | Pod Identity를 사용할 수 없으므로 AWS 권한이 필요하면 IRSA 필요 |
| Cluster 운영 | 새 EKS 환경이며 기존 IRSA 운영 자산 없음 | 기존 방식을 유지해야 하는 전환 비용 없음 |
| 향후 환경 분리 | `prod`·`non-prod`를 별도 Cluster로 분리할 가능성 | 같은 IAM Role을 여러 Cluster에서 재사용하는 방식을 고려 |

#### IRSA와 Pod Identity 비교

| 구분 | IRSA | EKS Pod Identity |
| --- | --- | --- |
| `ServiceAccount → IAM Role` 연결 | ServiceAccount annotation에 Role ARN 지정 | EKS Association에 `Cluster + Namespace + ServiceAccount → IAM Role` 등록 |
| Role 사용 가능 여부 확인 | IAM Role Trust Policy에 Cluster OIDC Issuer·Namespace·ServiceAccount 조건 지정 | EKS Auth API가 Association을 확인 |
| 임시 자격 증명 경로 | Pod의 AWS SDK → AWS STS | Pod의 AWS SDK → 같은 Node의 Pod Identity Agent → EKS Auth API |
| IAM Role Trust Policy | OIDC Provider를 신뢰하고 허용 ServiceAccount를 직접 지정 | `pods.eks.amazonaws.com` EKS 서비스 주체를 신뢰. 실제 Pod↔Role 연결은 Association에서 제한 |
| Cluster 추가·교체 | 같은 Role을 재사용하려면 새 Cluster OIDC Issuer 조건을 Role마다 추가 | 새 Cluster에 Association만 추가해 Role Trust Policy 재사용 가능 |
| 지원 환경 | EC2 Node·Fargate·EKS 밖 Kubernetes 등 OIDC 사용 환경 | EKS의 Linux EC2 Worker Node만 지원 |

#### V3 선택 근거

| V3 조건 | 판단 |
| --- | --- |
| 새 EKS 환경 | 기존 IRSA 설정·운영 절차를 유지하거나 이전할 이유가 없음 |
| 기본 Workload는 Linux EC2 Node | Pod Identity Agent를 사용할 수 있음 |
| `prod`·`non-prod` Cluster 분리 가능성 | 동일 AWS 계정 안에서는 Cluster별 Association만 추가해 IAM Role 재사용 가능 |
| Fargate는 조건부 사용 | AWS 권한이 필요한 Fargate Workload만 IRSA로 예외 처리 |

> **결정**
>
> **기본** — Managed Node Group·Karpenter Node의 Controller·Application Pod에는 **EKS Pod Identity**를 사용한다.
>
> **예외** — Fargate처럼 Pod Identity를 지원하지 않는 실행 환경에서 AWS 권한이 필요하면 **IRSA**를 사용한다.

</details>

</details>


