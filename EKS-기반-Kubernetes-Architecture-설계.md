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
| Redis | 채팅 처리의 분산 락·SSE Pub/Sub·Rate Limit에 사용하므로 `prod`·`staging` Namespace에 각각 Redis StatefulSet 1 Pod를 배포한다. 초기에는 단일 Pod 중단을 수용하고, Replica·Sentinel 등 고가용성 구성은 운영 고도화 단계에서 결정한다. |
| RabbitMQ | 챗봇 비동기 요청을 보관하는 EKS 내부 Stateful Workload로 운영한다. |
| S3 | Cluster 밖 AWS 서비스로 유지한다. |
| Qdrant | Stateful 데이터 계층이므로 Kubernetes Pod로 이전하지 않고 Cluster 밖에 분리한다. 저장소·백업·복구 방식은 MySQL과 함께 데이터 계층 설계에서 다룬다. |
| AI API·Embedding | AI API와 `embedding-service`는 EKS 실행 대상으로 포함한다. `embedding-service`는 AWS GPU Node에서 벡터를 생성하고, 생성형 모델 추론은 RunPod 외부 환경을 호출한다. |
| Frontend | S3 기반 정적 Frontend 제공 방식을 유지한다. |
| Application 실행 | ECS Fargate의 API 실행 영역을 EKS의 `resident-api`, `manager-api`, `sse-connection`, AI 요청 Consumer, AI API·`embedding-service`, 정기 작업으로 전환한다. 문서 색인은 `manager-api` 내부 Scheduler가 처리한다. |

EKS는 여러 Application을 독립적으로 배포·확장·운영하는 실행 플랫폼 역할을 맡는다. MySQL의 복제·백업·복구 방식은 이후 데이터 계층 설계에서 계속 관리한다.

</details>

<details>
<summary><strong>1.2. 스테이징·운영 환경 분리 범위</strong></summary>

V3 초기에는 EKS Cluster를 환경마다 분리하지 않는다. 하나의 EKS Cluster 안에서 `staging`, `prod` Namespace로 환경을 구분한다. `dev`는 개발자 로컬 실행 환경으로 두고, 상시 EKS Namespace로 운영하지 않는다.

| 구분 | 결정 | 이유 |
| --- | --- | --- |
| VPC | 하나의 기존 V2 VPC를 공유 | 기존 데이터·메시지 구성요소와의 네트워크 경로를 유지하고, 별도 VPC 연결과 NAT·라우팅 운영을 늘리지 않는다. |
| EKS Cluster | 하나 | 초기 Kubernetes 도입 단계에서 Control Plane, Add-on, Node, 관측 대상을 불필요하게 늘리지 않는다. |
| 환경 | `staging`·`prod` Namespace 분리 | 배포 전 통합 검증과 실제 운영의 리소스 이름·접근 권한·배포 대상을 논리적으로 구분한다. 세부 RBAC·ResourceQuota·NetworkPolicy는 이후 설계한다. |

> **결정**
>
> V3 초기에는 기존 V2 VPC 안에 EKS Cluster 하나를 구성하고, `staging`·`prod` Namespace로 환경을 분리한다. `dev`는 로컬 개발 환경으로 운영한다.
>
> 여러 Cluster의 Control Plane·Add-on·Node를 운영하는 부담보다, 하나의 Cluster 안에서 공통 운영 기준을 빠르게 정립하는 것을 우선한다.

</details>

<details>
<summary><strong>1.3. Cluster 분리 재검토 기준</strong></summary>

Namespace, RBAC, ResourceQuota, 전용 Node Group으로 환경 간 영향을 충분히 제한할 수 있다. 다만 Cluster 자체의 변경은 모든 Namespace가 공유한다.

다음 상황에서는 `prod Cluster`와 `non-prod Cluster` 분리를 재검토한다.

- Kubernetes 버전, CNI·CoreDNS 등 Add-on, Node Group 변경을 운영 적용 전에 독립 Cluster에서 반복 검증해야 하는 경우
- 스테이징 부하가 환경별 정책과 전용 Node Group만으로도 운영에 영향을 주는 경우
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
| Redis | 채팅 락·SSE 이벤트·Rate Limit 중단 영향 | 환경별 StatefulSet 1 Pod로 EKS 내부에 배포한다. 초기에는 짧은 중단을 수용하고, 장애 영향과 사용량을 바탕으로 고가용성 구성을 결정 |
| Qdrant | Stateful 데이터 계층 장애 영향 | Kubernetes와 분리하고, 가용성·복제·백업·복구는 데이터 계층 설계에서 별도 결정 |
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
| 저장소 | EBS Volume 연결 불가. 임시 저장소 또는 EFS Static Volume 사용 | MySQL·Qdrant·S3는 Cluster 밖에 있으므로 API 실행에는 직접 제약이 적다. EBS가 필요한 RabbitMQ StatefulSet은 Fargate 대상이 될 수 없다. |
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
| 문서 색인 | `manager-api` Scheduler | MySQL Outbox를 읽어 AI API에 색인 요청 |
| 정기 처리 | Batch Job·CronJob | 정해진 시각에 실행하고 완료 후 종료되는 작업 |

이 중 **MQ를 사용하는 흐름은 챗봇 요청**이다. 문서 색인은 `manager-api` 내부 Scheduler가 처리하고, 정기 작업은 Job 실행 흐름으로 구분한다.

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

manager-api Scheduler ── MySQL 색인 Outbox ── AI API

Batch Job·CronJob ── 실행 목적에 필요한 MySQL·AI API 등
```

| 출발 Workload | 허용 대상 | 목적 |
| --- | --- | --- |
| `resident-api` | MySQL·Redis·S3·RabbitMQ | 서비스 데이터·캐시·파일 처리, 챗봇 작업 발행 |
| `manager-api` | MySQL·Redis·S3·AI API | 관리자 기능과 문서 등록, 색인 Outbox 처리 |
| `sse-connection` | Redis·사용자 브라우저 | Redis Pub/Sub 구독, SSE 이벤트 전달 |
| AI 요청 Consumer | RabbitMQ·AI API·MySQL·Redis | Chat 요청 소비, AI 처리 후 응답 저장·락 해제·SSE 이벤트 발행 |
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

인터넷에서 시작한 요청은 ALB를 통해 `resident-api`, `manager-api`, `sse-connection`에만 전달한다. AI API, `embedding-service`, RabbitMQ, `chat-consumer`는 외부 Ingress 대상으로 두지 않는다.

**환경 Namespace 간 통제**

V3는 하나의 EKS Cluster 안에서 `staging`·`prod` Namespace를 환경 경계로 사용한다. 이후 NetworkPolicy로 환경 사이 Pod 통신을 기본 차단한다. 환경별 Namespace는 배포 대상, Secret, 자원 상한, NetworkPolicy를 분리하는 기준이 된다.

| Namespace 구성 기준 | 장점 | V3 판단 |
| --- | --- | --- |
| 환경 기준 | 운영·검증 환경의 배포·설정·통신을 독립적으로 관리 | `staging`·`prod`로 사용 |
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
| 환경 경계 | `staging`·`prod` Namespace 사이 Pod 통신 기본 차단 | 검증 환경의 호출·설정이 운영 환경으로 섞이는 것을 방지 | Platform 공통 정책 |
| 내부 Workload | API·Consumer·AI API·RabbitMQ 사이에 필요한 Label·Namespace·TCP/UDP 포트 통신만 Allow | 오배포 또는 Pod 침해 시 다른 Workload·데이터 계층으로 영향이 확산되는 범위를 줄임 | Application 요구를 Platform 팀이 검토·반영 |
| 공통 외부 Egress | Application Pod의 일반 Internet Egress 기본 차단 | 의도하지 않은 외부 의존성, 자격 증명·데이터 유출 경로, 임의 API 호출을 줄임 | Platform 공통 정책 |
| AI 외부 호출 예외 | AI API만 `api.runpod.ai:443`으로 생성형 모델 요청 허용 | RunPod 호출은 AI API에 필요하지만, `resident-api`·Consumer 등 다른 Workload에는 해당 권한이 필요하지 않음 | AI 요구를 Platform 팀이 승인·반영 |
| 데이터 계층 | Cluster 밖 MySQL·Qdrant·S3 접근을 역할별로 제한 | NetworkPolicy만으로는 충분하지 않으므로 Security Group·NAT·IAM을 함께 적용 | Platform·Application 책임 분리 |
| Redis 내부 통신 | API·Consumer·SSE Pod에 필요한 Redis 포트 통신만 Allow | 락·Pub/Sub·Rate Limit 경로를 필요한 Workload로만 제한 | Platform 공통 정책 |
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

V3는 기존 AWS VPC 안에서 EKS를 운영하며, ALB·Security Group·NAT·S3와 Cluster 밖 MySQL·Qdrant에 연결한다. Redis는 Cluster 내부 Stateful Workload로 운영한다. On-premise 또는 Multi-cloud로 Pod 네트워크를 이전해야 하는 요구는 현재 없다.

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
| Service type | `ClusterIP` | `NodePort` |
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

---

<a name="resource-naming-conventions"></a>
<details>
<summary><h2>8. Kubernetes 리소스 명명·Label 규칙</h2></summary>

V3는 환경·Workload·Pod를 아래 규칙으로 식별한다. 이후 Service·NetworkPolicy·RBAC·GitOps 설정은 이 이름을 공통으로 사용한다.

<details>
<summary><strong>8.1. Namespace 규칙</strong></summary>

V3 Namespace는 시스템·Platform·Application 영역으로 구분한다.

| 영역 | Namespace | 용도 |
| --- | --- | --- |
| Kubernetes 기본 | `kube-system`, `kube-public`, `kube-node-lease` | EKS·Kubernetes 시스템 구성요소. Application 배포 대상이 아님 |
| Application | `staging`, `prod` | 환경별 API·SSE·Consumer·AI·RabbitMQ Workload |
| CNI | `cilium-system` | Cilium 구성요소 |
| Node 확장 | `karpenter` | Karpenter 구성요소 |
| GitOps | `argocd` | Argo CD 구성요소 |
| 관측 | `monitoring` | 관측 도구를 도입할 때 사용 |

`default` Namespace에는 V3 리소스를 배포하지 않는다. Application 환경은 `staging`, `prod` Namespace로 구분하므로 리소스 이름에 환경명을 반복하지 않는다. 팀·기능별 Namespace는 현재 만들지 않고, API·AI·RabbitMQ 등 Application Workload는 각 환경 Namespace 안에 배치한다.

</details>

<details>
<summary><strong>8.2. Workload 이름</strong></summary>

Application Workload와 Service는 소문자 `<업무·기능>-<역할·용도>` 형식으로 작성한다. 역할·용도는 아래 단어를 사용한다.

| 역할 | 용도 | 이름 예시 |
| --- | --- | --- |
| `api` | HTTP 요청 처리 | `resident-api`, `manager-api`, `ai-api` |
| `sse` | SSE 연결 유지 | `sse-connection` |
| `consumer` | RabbitMQ 메시지 소비 | `chat-consumer` |
| `worker` | 배치·백그라운드 작업 | `index-worker` |
| `embedding` | GPU 임베딩 처리 | `embedding-service` |

</details>

<details>
<summary><strong>8.3. 연관 리소스·Service 이름</strong></summary>

Deployment와 Service는 Workload 기준 이름을 그대로 사용한다. 나머지 리소스는 목적을 접미사로 붙인다.

| 리소스 | 이름 규칙 | 예시 |
| --- | --- | --- |
| Deployment·Service | `<workload>` | `resident-api` |
| ServiceAccount | `<workload>-sa` | `resident-api-sa` |
| HPA·PDB | `<workload>-hpa`, `<workload>-pdb` | `resident-api-hpa` |
| ConfigMap | `<workload>-config` | `ai-api-config` |
| Secret | `<workload>-<용도>-secret` | `rabbitmq-auth-secret` |
| NetworkPolicy | `<적용 Workload>-<통신 목적>` | `resident-api-egress`, `ai-api-runpod-egress` |
| Namespace 기본 차단 정책 | `<namespace>-default-deny` | `prod-default-deny` |

Pod 간 통신은 Pod IP가 아니라 Service 이름을 사용한다. 같은 Namespace에서는 `rabbitmq`, 다른 Namespace에서는 `rabbitmq.prod` 또는 전체 Service DNS 이름을 사용한다.

</details>

<details>
<summary><strong>8.4. Label·Selector·Annotation</strong></summary>

모든 Application Workload는 `name`과 `component` Label로 Pod를 식별한다.

```text
app.kubernetes.io/name: resident-api
app.kubernetes.io/component: api
```

| Label | 역할 | 예시 |
| --- | --- | --- |
| `name` | 특정 Workload 선택 | `resident-api` |
| `component` | 같은 역할의 Workload를 함께 선택 | `api`, `sse`, `consumer`, `worker`, `ai`, `embedding`, `broker` |

Service는 `name` Label로 정확한 Pod를 선택한다. NetworkPolicy·관측 설정은 필요한 경우 `name`으로 개별 Workload를, `component`로 API·Consumer 같은 역할 단위를 선택한다. Deployment의 Selector와 Pod Template Label에는 같은 `name`·`component` 값을 사용한다.

향후 Backend·AI·Platform 팀별 운영 책임, 알림·대시보드, 비용 분석을 구분할 필요가 생기면 `<조직 도메인>/owner: backend|ai|platform` Label을 추가한다. 현재는 팀별 Label을 공통 규칙으로 넣지 않는다.

</details>

<details>
<summary><strong>8.5. Cluster 범위 리소스 이름</strong></summary>

NodePool·EC2NodeClass·ClusterRole·CiliumClusterwideNetworkPolicy처럼 Namespace에 속하지 않는 리소스는 Cluster 전체에서 이름이 하나여야 한다. 환경명이 아니라 역할·목적을 이름에 사용한다.

| 리소스 | 이름 규칙 | 예시 |
| --- | --- | --- |
| Karpenter NodePool·EC2NodeClass | 용도명 | `general`, `gpu` |
| ClusterRole·ClusterRoleBinding | `<운영 역할>` | `platform-operator`, `platform-readonly` |
| Cilium Cluster 범위 정책 | `platform-<목적>` | `platform-common-egress` |

</details>

<details>
<summary><strong>8.6. Service Port 이름</strong></summary>

Container와 Service의 Port에는 번호 대신 역할 이름을 함께 사용한다. 실제 Port 번호는 Workload 설계에서 정하고, Service의 `targetPort`는 이 이름을 참조한다.

| 용도 | Port 이름 |
| --- | --- |
| HTTP API·SSE | `http` |
| Metrics | `metrics` |
| RabbitMQ 클라이언트 통신 | `amqp` |

```yaml
ports:
  - name: http
    port: 80
    targetPort: http
```

</details>

</details>

---

<a name="workload-operations"></a>
<details>
<summary><h2>9. Pod 실행 유형·자원 기준</h2></summary>

8장에서 리소스 이름과 Label 규칙을 정했다. 이제 Workload별 실행 특성과 Pod 하나가 확보해야 할 초기 자원 기준을 정한다. Replica 확장, Node 배치, Probe·장애 대응 기준은 다음 단계에서 함께 설계한다.

<details>
<summary><strong>9.1. Workload 실행 유형</strong></summary>

모든 Pod에 같은 자원·운영 기준을 적용하지 않는다. V3 Workload는 실행 방식에 따라 다음과 같이 구분한다.

| 실행 유형 | Workload | 운영 시 중점 |
| --- | --- | --- |
| HTTP API | `resident-api`, `manager-api` | 사용자 요청 처리, MySQL·Redis·S3·RabbitMQ 연동 |
| SSE 연결 | `sse-connection` | 장시간 사용자 연결 유지, Redis Pub/Sub 이벤트 전달 |
| Queue Consumer | `chat-consumer` | RabbitMQ 메시지 소비, AI 응답 저장·이벤트 발행 |
| 정기 작업 | Batch Job·CronJob | 실행 주기, 중복 실행, 실패 재처리 |
| AI API | `ai-api` | AI 요청 처리, Qdrant·RunPod 연동 |
| GPU 처리 | `embedding-service` | Embedding 모델 실행, GPU 사용 |
| Stateful Broker | RabbitMQ | Chat 요청 Queue 저장·전달, Replica 동기화 |
| Stateful Runtime | Redis | 채팅 락·SSE Pub/Sub·Rate Limit 처리 |
| 관측 구성요소 | Metrics·Log·Dashboard 도구 | Cluster 내부 Stateful 운영 여부와 관리형 서비스 사용 여부 |

HTTP API·SSE·AI API는 지속적으로 실행되는 Application Workload다. Consumer는 메시지를 처리하고, RabbitMQ와 Redis는 상태를 유지하는 Stateful Workload다. Batch는 필요할 때만 실행 후 종료된다. 이 구분을 기준으로 Pod 하나의 초기 자원값을 정한다.

</details>

<details>
<summary><strong>9.2. Pod 자원 요청·제한 초기 기준</strong></summary>

각 Workload의 주 Application Container에 `requests`와 `limits`를 선언한다. `requests`는 Pod 배치에 필요한 최소 CPU·Memory·GPU이고, `limits`는 Container 하나가 사용할 수 있는 최대 자원이다.

아래 값은 확정 사양이 아니다. 실제 부하 수치가 없으므로 V2의 API Task `1 vCPU / 2 GiB`를 출발점으로 두고, SSE의 장시간 연결, Consumer의 메시지 처리, AI API의 외부 응답 대기, RabbitMQ의 상태 유지처럼 Workload별 특성을 반영해 초기값을 정한다.

| Workload | 초기 `requests` | 초기 `limits` | 초기 판단 |
| --- | --- | --- | --- |
| `resident-api`, `manager-api` | CPU `500m`, Memory `1Gi` | CPU `1`, Memory `2Gi` | V2 API Task의 `1 vCPU / 2GiB`를 출발점으로 JVM API의 기동·일반 요청 처리 여유를 확보한다. |
| `sse-connection` | CPU `100m`, Memory `256Mi` | CPU `500m`, Memory `512Mi` | CPU보다 동시 연결에 따른 Memory 증가량을 우선 확인한다. |
| `chat-consumer` | CPU `250m`, Memory `512Mi` | CPU `1`, Memory `1Gi` | Queue 소비·응답 저장 작업의 초기 기준으로 둔다. |
| `complaint-feedback-batch` | CPU `500m`, Memory `1Gi` | CPU `1`, Memory `2Gi` | 정기 실행 Pod이며 HTTP 요청을 받지 않으므로 V2 API Task 상한보다 낮은 요청량에서 시작한다. |
| `ai-api` | CPU `500m`, Memory `1Gi` | CPU `2`, Memory `2Gi` | RunPod 대기와 Qdrant 연동을 수행하는 AI API의 초기 여유다. |
| `embedding-service` | CPU `2`, Memory `4Gi`, GPU `1` | CPU `2`, Memory `4Gi`, GPU `1` | GPU 한 장을 전용으로 요청하는 시작값이며, 모델·Batch Size 확정 뒤 재측정한다. |
| RabbitMQ Replica | CPU `1`, Memory `2Gi` | CPU `1`, Memory `2Gi` | Quorum Queue 상태를 유지하는 전용 Workload로, Node 자원 부족 시 축출되지 않도록 동일하게 선언한다. |
| `prod` Redis | CPU `1`, Memory `1Gi` | CPU `1`, Memory `1Gi` | 채팅 락·SSE Pub/Sub이 Node 자원 압박으로 중단되지 않도록 고정 확보한다. |
| `staging` Redis | CPU `100m`, Memory `256Mi` | CPU `500m`, Memory `512Mi` | 검증 환경의 단일 Redis 시작값이다. 실제 사용량을 확인해 조정한다. |

GPU는 `nvidia.com/gpu: 1`처럼 `requests`와 `limits`에 동일하게 선언한다. GPU의 실제 Memory 사용량, CPU·Memory 값은 Embedding 모델과 Batch Size가 확정된 뒤 GPU 부하 테스트로 조정한다.

#### QoS 기준

QoS Class는 별도로 지정하지 않고, CPU·Memory `requests`와 `limits` 관계로 결정한다.

| QoS | 대상 | 적용 이유 |
| --- | --- | --- |
| `Guaranteed` | RabbitMQ, `embedding-service`, `prod` Redis | Queue 복제 상태·GPU 모델·채팅 락과 SSE Pub/Sub은 중단·축출 비용이 크다. 필요한 자원을 고정 확보한다. |
| `Burstable` | API·SSE·Consumer·Batch·AI API, `staging` Redis | 평시 필요량만 예약하고 필요할 때 limit까지 사용할 수 있게 한다. API·SSE는 HPA로 확장하고, Consumer·Batch는 각 실행 기준에 따라 운영한다. |
| 사용하지 않음 | `BestEffort` Pod | 자원을 선언하지 않은 Pod는 Node 압박 시 우선 축출될 수 있으므로 사용하지 않는다. |

V3 배포 후에는 Workload별 CPU·Memory 사용량, 지연, 오류·재시작 수를 측정해 `requests`와 `limits`를 조정한다. 따라서 현재 값은 배치와 초기 운영을 위한 기준선이며, 부하 테스트 결과로 더 정확한 값으로 갱신한다.

</details>

</details>

---

<a name="workload-placement"></a>
<details>
<summary><h2>10. Node 배치·Workload 확장·가용성 기준</h2></summary>

9장에서 Workload별 Pod 초기 자원값을 정했다. 이제 각 Pod를 어느 Node에 배치하고, Replica가 늘거나 Node가 장애가 났을 때 어떻게 분산·복구할지 정한다.

<details>
<summary><strong>10.1. 환경·역할별 Node 구성</strong></summary>

Namespace만 나누면 `staging` Pod와 `prod` Pod가 같은 Worker Node의 자원을 함께 사용한다. V3는 사용자 요청·RabbitMQ·Redis는 환경별로 분리하고, 관측·GPU처럼 공용으로 쓰는 비용이 큰 영역만 공유한다.

#### Node 영역

`prod-general`처럼 표시한 이름은 Node 한 대의 이름이 아니라, 같은 Label·Taint와 배치 규칙을 공유하는 **논리적 영역**이다. 기본 용량은 Managed Node Group이 유지하고, 자리가 부족할 때 같은 영역의 Karpenter NodePool이 Node를 추가한다.

```text
Worker Node 구성

prod
└─ prod-general     API · SSE · Consumer · AI API · RabbitMQ 3 Replica · Redis
                     └─ 기본: Managed Node Group 3대 / 확장: prod Karpenter NodePool
                        RabbitMQ Replica는 서로 다른 Node에 하나씩 배치

staging
└─ staging-general  staging API · SSE · Consumer · AI API · RabbitMQ 1 Replica · Redis
                     └─ 기본: 작은 Managed Node Group / 확장: staging Karpenter NodePool

공용
├─ observability    Prometheus · Loki · Grafana
│                    └─ 관측 전용 Managed Node Group
└─ gpu              embedding-service
                     └─ GPU Pod가 Pending일 때 Karpenter GPU NodePool이 Node 생성
```

- `prod`와 `staging`의 일반 Node를 나누어, staging 배포·테스트가 prod API·SSE의 자원을 사용하지 못하게 한다.
- 관측과 GPU는 두 환경이 함께 사용한다. 특히 GPU는 환경별로 상시 Node를 두지 않고 필요할 때만 생성한다.

</details>

<details>
<summary><strong>10.2. API·SSE 실행·확장 기준</strong></summary>

`resident-api`·`manager-api`·`sse-connection`은 Internet 요청을 받으므로 기본 Replica를 유지한다. 아래는 `prod`의 검증 전 초기 HPA 설정이다.

| Workload | 최소 Replica | 초기 최대 Replica | 확장 기준 |
| --- | --- | --- | --- |
| `resident-api` | 2 | 8 | CPU 평균 사용률 70% |
| `manager-api` | 2 | 12 | CPU 평균 사용률 70% |
| `sse-connection` | 3 | 12 | Pod당 활성 SSE 연결 1,000개 |

V2 Backend 75 RPS 시험과 V3 사건 피크 900 RPS 가정, V2 SSE의 Task당 약 1,150개 연결 검증 기준을 출발점으로 잡은 초기 상한이다. SSE 12 Replica는 초기 운영·검증 상한이며, V3의 사건 시 3만 연결 수용 여부는 부하 테스트 뒤 Pod당 연결 기준과 함께 다시 정한다. HPA 축소 안정화 구간은 5분으로 둔다.

- API는 요청 처리량과 직접 연결되는 CPU 평균 사용률을 기준으로 확장한다.
- SSE는 연결 수가 Memory·Socket·Heartbeat 부하를 더 직접적으로 나타내므로 활성 연결 수를 기준으로 확장한다. Memory·CPU·파일 디스크립터는 경보·부하 테스트 지표로 확인한다.

#### API·SSE 공통 운영값

```text
분산        Node·AZ 분산 · maxSkew 1 · ScheduleAnyway
계획 중단   PDB minAvailable 1
Rolling Update  maxSurge 1 · maxUnavailable 0
종료        Readiness 제외 → 30초 드레인 → 전체 60초 안에 종료

Startup     /liveness · 10초 간격 · 5초 Timeout · 12회 실패까지 대기
Readiness   /readiness · 10초 간격 · 5초 Timeout · 3회 실패 시 요청 제외
Liveness    /liveness · 30초 간격 · 5초 Timeout · 3회 실패 시 재시작
ALB         /readiness · 10초 간격 · 5초 Timeout · 정상·실패 2회
```

`startupProbe` 120초와 ALB 설정은 V2 기동 이력을 반영한 초기값이다. Liveness는 MySQL·Redis 일시 장애가 아니라 Application Process 정지에만 실패하도록 구현한다.

</details>

<details>
<summary><strong>10.3. 비동기·정기 작업 실행 기준</strong></summary>

챗봇 요청 Consumer는 계속 실행되는 비동기 Workload이고, 민원 AI 피드백은 하루 한 번 실행되는 Batch 작업이다. API처럼 요청량만으로 Pod 수를 늘리지 않고, AI 처리 동시성과 작업 중복을 기준으로 운영한다.

#### `chat-consumer`

```text
평상시 실행       Deployment 1 Pod
Pod 내부 Consumer 일반 Consumer 8개 · DLQ Consumer 1개 · prefetch: 1
AI 동시 호출      전체 8건 제한 · Consumer Pod가 일시적으로 2개가 되어도 초과하지 않도록 Application에서 제어
확장              HPA·KEDA 미적용

Rolling Update    maxSurge: 1 · maxUnavailable: 0
종료 유예          terminationGracePeriodSeconds: 150
Startup           Application 기동 완료 대기 · 10초 간격 · 5초 Timeout · 12회 실패까지 대기
Readiness         RabbitMQ 연결·Consumer 등록 완료 · 10초 간격 · 5초 Timeout · 3회 실패 시 Ready 제외
Liveness          Application Process 정지 여부 · 30초 간격 · 5초 Timeout · 3회 실패 시 재시작
```

#### Queue 경보 초기값

```text
Queue 적체 수       80건 이상 경고 · 100건 이상 위험
최장 대기 시간       120초 이상 경고 · 150초 이상 위험
DLQ 메시지 수        1건 이상 즉시 경보
```

Queue 최대 길이 110건과 요청 대기 한도 160초를 기준으로, 한도에 도달하기 전 대응할 수 있도록 경고·위험 구간을 둔다. 초기값은 RabbitMQ Consumer 구현 뒤 부하 테스트로 조정한다.

#### 민원 AI 피드백 Batch

| 항목 | 초기 기준 |
| --- | --- |
| 실행 방식 | CronJob |
| 실행 단위 | 실행 시마다 Batch Pod 1개를 생성하고, 처리 완료 후 종료 |
| 실행 시각 | 매일 00:00 KST |
| 시간대 | `timeZone: Asia/Seoul` |
| 동시 실행 | `concurrencyPolicy: Forbid` |
| 놓친 실행 | `startingDeadlineSeconds: 1800` · 자정 이후 30분 안에 복구되면 실행 |
| 최대 실행 시간 | `activeDeadlineSeconds: 14400` · 4시간을 넘기면 실패 처리 |
| Pod 재시작 | `restartPolicy: Never` |
| 실패 Job 재실행 | `backoffLimit: 0` · Pod 실패 시 전체 Batch를 자동 재실행하지 않고 실패 경보 |
| 완료 Job 보관 | 최근 성공 3개 · 실패 7개 |

민원 AI 피드백은 일반 API Pod와 분리된 Batch Pod에서 실행한다.

</details>

<details>
<summary><strong>10.4. AI API·GPU 실행 기준</strong></summary>

AI API는 RunPod·Qdrant와 통신하고, `embedding-service`는 GPU에서 벡터를 생성한다. 두 Workload는 외부 HTTP 요청 수보다 AI 처리 동시성·GPU 모델 자원이 먼저 제약이 되므로, API·SSE와 다른 기준으로 운영한다.

#### `ai-api`

```text
평상시 실행       Deployment 2 Replica
배치              prod-general Node · Node·AZ 분산
확장              초기 HPA 미적용

계획 중단          PDB minAvailable: 1
Rolling Update    maxSurge: 1 · maxUnavailable: 0
종료 유예          terminationGracePeriodSeconds: 150
Startup           /health · 10초 간격 · 5초 Timeout · 30회 실패까지 대기
Readiness         /health · 10초 간격 · 5초 Timeout · 3회 실패 시 요청 제외
Liveness          /health · 30초 간격 · 5초 Timeout · 3회 실패 시 재시작
```

Chat AI 요청은 전체 동시 호출 8건 안에서 AI API로 전달된다. AI API는 RunPod 응답을 기다리는 비중이 크므로 CPU 사용률만으로 Replica를 늘리지 않는다. Liveness는 RunPod·Qdrant의 일시 장애가 아니라 Application Process 정지에만 실패하도록 구현한다. AI API 자체의 동시 처리 수·지연·오류율을 측정한 뒤 HPA 적용 여부와 상한을 정한다.

#### `embedding-service`

```text
평상시 실행       Deployment 1 Replica
배치              GPU NodePool만 선택 · GPU 1개 요청
확장              초기 HPA 미적용
Node 생성          GPU Pod가 Pending이면 Karpenter가 GPU Node 생성
Rolling Update    maxSurge: 0 · maxUnavailable: 1

종료 유예          terminationGracePeriodSeconds: 120
Startup           /health · 10초 간격 · 5초 Timeout · 30회 실패까지 대기
Readiness         /health · 10초 간격 · 5초 Timeout · 3회 실패 시 요청 제외
Liveness          /health · 30초 간격 · 5초 Timeout · 3회 실패 시 재시작
```

`embedding-service`를 1 Replica로 유지하므로 GPU Node도 평소에는 1대 실행된다. 현재 G 계열 On-Demand 할당량은 4 vCPU이므로 GPU Node도 최대 1대만 생성한다. 업데이트는 기존 Pod를 종료한 뒤 새 Pod를 생성하는 방식으로 진행한다. Karpenter는 GPU Node를 필요할 때 생성하거나 장애 뒤 교체하지만, 실행 중인 GPU Pod를 자동으로 0개로 줄이지 않는다. 모델·GPU 사용률·처리 시간을 측정한 뒤 GPU 사양과 Replica 확장 기준을 정한다.

</details>

<details>
<summary><strong>10.5. Stateful Workload·저장소·복구 기준</strong></summary>

RabbitMQ와 관측 데이터는 Pod가 교체되어도 유지되어야 한다. 반면 Node 로컬 디스크는 Pod가 다른 Node로 이동하면 함께 사용할 수 없으므로, 상태 데이터는 EBS PVC 또는 S3에 분리한다. Redis의 영속화·PVC 사용 여부는 초기 구현 뒤 별도로 결정한다.

#### 공통 EBS PVC 기준

| 항목 | 기준 |
| --- | --- |
| Provisioner | EBS CSI Add-on |
| Volume 유형 | `gp3` |
| Binding 방식 | `WaitForFirstConsumer` |

`WaitForFirstConsumer`는 Pod가 먼저 배치된 AZ에 EBS Volume을 생성한다. EBS는 하나의 AZ 안에서만 연결할 수 있으므로, 여러 AZ에 배치되는 RabbitMQ·Prometheus Pod와 Volume의 위치를 맞춘다.

#### RabbitMQ

| 항목 | 기준 |
| --- | --- |
| 실행 방식 | StatefulSet 3 Replica · Quorum Queue |
| 저장소 | Replica마다 `20Gi` EBS PVC |
| 배치 | `prod-general`의 서로 다른 Node에 하나씩 배치 |
| Replica 주소 | Headless Service `rabbitmq-headless` |
| Application 접속 | ClusterIP Service `rabbitmq.prod.svc.cluster.local:5672` |
| 계획 중단 | PDB `minAvailable: 2` |

`rabbitmq-headless`는 Replica의 고정 DNS 이름을 제공하고, Application은 일반 Service `rabbitmq`로만 접속한다. Node 한 대가 장애 나면 남은 두 Replica가 과반을 유지하며, StatefulSet은 같은 번호의 Pod와 PVC를 다시 연결한다.

#### Redis

Redis는 `prod`·`staging` Namespace에 각각 배포해 환경의 락·SSE Pub/Sub·Rate Limit 상태가 섞이지 않게 한다.

| 항목 | 초기 기준 |
| --- | --- |
| 실행 방식 | 환경별 StatefulSet 1 Pod |
| 자원 | `prod`: CPU `1` · Memory `1Gi` Guaranteed / `staging`: CPU `100m` · Memory `256Mi` request, CPU `500m` · Memory `512Mi` limit |
| 저장소 | PVC 없이 메모리 상태로 시작. 재시작 뒤 최종 답변·처리 상태는 MySQL 기준으로 확인 |
| Service | `redis-headless`는 StatefulSet Pod 주소용, `redis` ClusterIP는 Application 접속·Prometheus 수집용 (`6379`, `9121`) |
| 접근 허용 | `resident-api`, `manager-api`, `chat-consumer`, `sse-connection`만 TCP `6379` 허용 |
| 상태 확인 | `redis-cli ping`: Startup 5초 간격·최대 60초, Readiness 5초 간격·3회 실패 시 제외, Liveness 10초 간격·3회 실패 시 재시작 |
| 관측 | `redis-exporter`의 `9121` 포트를 Prometheus가 수집 |
| 계획 중단·업데이트 | PDB 없음 · StatefulSet RollingUpdate · 종료 유예 30초 |

Redis 중단 때문에 Application Pod 전체를 재시작하거나 Ready 제외하지 않는다. Redis가 필요한 요청만 실패 처리·재시도하고, SSE 연결은 브라우저 재연결 뒤 MySQL의 최종 결과를 다시 조회한다.

초기 Redis는 단일 Pod 중단을 수용한다. Replica·Sentinel 기반 장애 조치, 영속화 방식과 PVC 사용 여부는 실제 사용량과 장애 영향 확인 뒤 운영 고도화 항목으로 결정한다.

#### 관측 구성·데이터

Prometheus·Loki·Grafana는 `observability` 전용 Managed Node Group에서 실행한다. API·RabbitMQ와 Node 자원을 경쟁하지 않게 해 장애 상황에서도 로그·메트릭을 확인할 수 있도록 한다.

| 대상 | 저장 위치 | 보관 기준 |
| --- | --- | --- |
| Prometheus 메트릭 | `30Gi` EBS PVC | 최근 15일 · TSDB 용량 상한 `24Gi` |
| Loki 로그: `prod` | S3 | 30일 |
| Loki 로그: `staging` | S3 | 7일 |

Prometheus는 최근 자원 사용량·지연·Queue 상태를 조회하는 용도로 EBS PVC의 TSDB에 보관한다. 15일 또는 `24Gi` 중 먼저 도달한 기준에 따라 오래된 메트릭부터 정리한다. Loki는 로그와 인덱스를 S3에 저장하고, Loki Compactor가 Namespace별 보관 기간을 적용한다.

</details>

<details>
<summary><strong>10.6. NodePool 용량·최종 배치 기준</strong></summary>

10.2~10.5에서 Workload별 Replica와 자원 요청량을 정했다. 이 절에서는 `requests × Replica`를 합산해 기본 Node 용량과 Karpenter 확장 상한을 정하고, 각 Workload가 어느 Node 영역에 배치될지 확정한다. `limits`는 Container가 순간적으로 사용할 수 있는 상한이며, Scheduler의 Node 배치 계산에는 사용하지 않는다.

#### `prod` 일반 Workload 요청량

| Workload | Pod당 `requests` | Pod당 `limits` | 평상시 Replica | 최대 Replica | 평상시 요청량 | 최대 요청량 |
| --- | --- | --- | ---: | ---: | --- | --- |
| `resident-api` | CPU `500m` · Memory `1Gi` | CPU `1` · Memory `2Gi` | 2 | 8 | CPU `1` · Memory `2Gi` | CPU `4` · Memory `8Gi` |
| `manager-api` | CPU `500m` · Memory `1Gi` | CPU `1` · Memory `2Gi` | 2 | 12 | CPU `1` · Memory `2Gi` | CPU `6` · Memory `12Gi` |
| `sse-connection` | CPU `100m` · Memory `256Mi` | CPU `500m` · Memory `512Mi` | 3 | 12 | CPU `300m` · Memory `768Mi` | CPU `1.2` · Memory `3Gi` |
| `chat-consumer` | CPU `250m` · Memory `512Mi` | CPU `1` · Memory `1Gi` | 1 | 1 | CPU `250m` · Memory `512Mi` | 동일 |
| `ai-api` | CPU `500m` · Memory `1Gi` | CPU `2` · Memory `2Gi` | 2 | 2 | CPU `1` · Memory `2Gi` | 동일 |
| RabbitMQ | CPU `1` · Memory `2Gi` | CPU `1` · Memory `2Gi` | 3 | 3 | CPU `3` · Memory `6Gi` | 동일 |
| `complaint-feedback-batch` | CPU `500m` · Memory `1Gi` | CPU `1` · Memory `2Gi` | 0 | 1 | - | CPU `500m` · Memory `1Gi` |
| Redis | CPU `1` · Memory `1Gi` | CPU `1` · Memory `1Gi` | 1 | 1 | CPU `1` · Memory `1Gi` | 동일 |
| **합계** |  |  |  |  | **CPU `7.55` · Memory `14.28Gi`** | **CPU `16.95` · Memory `33.5Gi`** |

`embedding-service`는 GPU NodePool을 사용하므로 일반 Workload 합계에서 제외한다.

#### `staging` 일반 Workload 요청량

`staging`은 고가용성 환경이 아니므로 API·SSE·Consumer·AI API·RabbitMQ를 각각 1 Pod씩 실행하며, 초기에는 HPA를 적용하지 않는다.

| Workload | Replica | `requests` 합계 |
| --- | ---: | --- |
| `resident-api` | 1 | CPU `500m` · Memory `1Gi` |
| `manager-api` | 1 | CPU `500m` · Memory `1Gi` |
| `sse-connection` | 1 | CPU `100m` · Memory `256Mi` |
| `chat-consumer` | 1 | CPU `250m` · Memory `512Mi` |
| `ai-api` | 1 | CPU `500m` · Memory `1Gi` |
| RabbitMQ | 1 | CPU `1` · Memory `2Gi` |
| Redis | 1 | CPU `100m` · Memory `256Mi` |
| **합계** |  | **CPU `2.95` · Memory `6Gi`** |

#### NodePool 용량

| Node 영역 | 기본 용량 | 추가 용량 | 용도 |
| --- | --- | --- | --- |
| `prod-general` | `t3a.xlarge` Standard 3대 · 명목 CPU `12` / Memory `48Gi` | Karpenter x86 `m/c` 계열 On-Demand · 최대 CPU `16` / Memory `64Gi` | `prod` 일반 Workload |
| `staging-general` | `t3a.xlarge` Standard 1대 · 명목 CPU `4` / Memory `16Gi` | Karpenter x86 `m/c` 계열 On-Demand · 최대 CPU `8` / Memory `32Gi` | `staging` 일반 Workload·부하 테스트 |
| `observability` | `t3a.medium` Standard 1대 · CPU `2` / Memory `4Gi` | 필요 시 상위 사양 검토 | Prometheus·Loki·Grafana |
| `gpu` | Karpenter `g4dn.xlarge` 최대 1대 · CPU `4` / Memory `16Gi` / T4 GPU 1장 | - | `embedding-service` |

`prod` 평상시 요청량은 기본 MNG의 명목 용량 안에 들어가고, HPA 최대와 Batch가 겹치는 구간은 Karpenter가 추가 Node로 수용한다. Kubernetes는 Node의 명목 CPU를 기준으로 Pod를 배치한다. 다만 `t3a.xlarge` Standard 3대의 지속 CPU 기준선 합계는 CPU `4.8`이므로, 실제 CPU 사용량과 CPU Credit을 확인해 지속 소진 시 기본 MNG를 고정 성능 인스턴스로 변경한다.

#### 최종 Pod 배치 기준

| 대상 | Node 선택 | 분산·보호 기준 |
| --- | --- | --- |
| `prod` API·SSE·Consumer·AI API·RabbitMQ·Redis | `environment=prod`, `role=general` Label이 있는 Node | 기본 MNG와 Karpenter Node 모두 허용 |
| `staging` 일반 Workload·Redis | `environment=staging`, `role=general` Label이 있는 Node | 기본 MNG와 Karpenter Node 모두 허용 |
| Replica가 2개 이상인 `prod` API·SSE·AI API | `prod-general` | `topologySpreadConstraints`로 Node·AZ에 최대한 분산 |
| RabbitMQ 3 Replica | `prod-general` | `podAntiAffinity`로 서로 다른 Node에 하나씩 배치 |
| Prometheus·Loki·Grafana | `role=observability` Label이 있는 Node | `observability` Taint를 허용한 Pod만 배치 |
| `embedding-service` | `role=gpu` Label이 있는 Node | GPU `1` 요청, `gpu` Taint를 허용한 Pod만 배치 |

환경 분리는 Node Label과 `nodeSelector`로 적용한다. 관측·GPU처럼 일반 Pod가 들어가면 안 되는 전용 Node에는 `NoSchedule` Taint와 해당 Workload의 `toleration`을 함께 적용한다. Cilium과 같은 Node 공통 DaemonSet은 모든 Node 영역에 실행할 수 있도록 예외를 둔다.

</details>

</details>

---

<a name="v3-kubernetes-architecture"></a>
<details>
<summary><h2>11. V3 Kubernetes Architecture</h2></summary>

앞 절에서 정한 네트워크, 외부 요청 경로, Workload 실행 단위, Node 배치와 외부 데이터 계층의 관계를 한 그림으로 정리한다.

<img width="1600" alt="V3 Kubernetes Architecture" src="https://github.com/user-attachments/assets/b3309626-2e8b-4d17-90a6-9c4a86343861" />

| 구분 | 구조 요약 |
| --- | --- |
| 외부 요청 | Browser → ALB → Ingress → `ClusterIP` Service → Ready Pod IP로 전달한다. |
| 비동기 AI 요청 | `resident-api` → RabbitMQ → `chat-consumer` → `ai-api` → RunPod 흐름으로 처리하고, 결과는 MySQL·Redis Pub/Sub을 거쳐 SSE로 전달한다. |
| 실행 환경 | `prod`는 일반 Managed Node Group 3대를 기본 용량으로 두고, `staging`은 1대로 운영한다. 자원이 부족하면 각 환경의 Karpenter NodePool이 추가 Node를 생성한다. |
| 데이터·관측 | MySQL·Qdrant·S3는 Cluster 밖에서 운영한다. RabbitMQ·Prometheus는 EBS PVC를 사용하고, Loki 로그는 S3에 저장한다. |

Pod 사이 화살표는 **대표 Replica의 통신 흐름**이다. 같은 Workload의 다른 Replica도 동일한 Service·외부 대상과 통신할 수 있으며, 특정 Replica에 역할이 고정되는 구조는 아니다.

</details>

---

<a name="helm-configuration"></a>
<details>
<summary><h2>12. Helm Chart·환경별 설정 구조</h2></summary>

11장에서 실행 중인 V3 구조를 정리했다. 이제 같은 Application 구조를 `staging`과 `prod`에 중복 작성하지 않고, 환경별 차이만 분리해 배포할 방법을 정한다.

<details>
<summary><strong>12.1. 환경별로 무엇을 다르게 관리하는가?</strong></summary>

`staging`은 기능 검증과 개발을 위한 단일 기본 Node 환경이고, `prod`는 실제 사용자 요청을 처리하는 고가용성 환경이다. 두 환경은 Deployment·Service·Probe 같은 **배포 구조는 같게** 유지하되, 아래 값은 분리해야 한다.

| 구분 | `staging` | `prod` |
| --- | --- | --- |
| Namespace | `staging` | `prod` |
| Replica·HPA | 각 Workload 기본 1개 · 초기 HPA 미적용 | API·SSE는 기본 Replica와 HPA 적용, Consumer·AI API·RabbitMQ·Redis는 앞 절의 고정 기준 적용 |
| 자원·Node 배치 | 검증용 requests·limits · `staging-general` 선택 | 운영 기준 requests·limits · `prod-general`, 관측·GPU NodePool 조건 적용 |
| 이미지 Tag | 검증 대상 불변 Tag | 검증·승인된 불변 Tag |
| Ingress | `staging-api.zipsai.co.kr` Host·ALB 규칙 적용 | `api.zipsai.co.kr` Host·ALB 규칙 적용 |
| 설정·Secret 참조 | staging용 ConfigMap·Parameter Store Secret 참조 | prod용 ConfigMap·Parameter Store Secret 참조 |

</details>

<details>
<summary><strong>12.2. 환경별 배포 YAML을 어떻게 관리할 것인가?</strong></summary>

12.1의 차이를 환경마다 YAML 전체를 복사해 관리하면, Probe·Service·NetworkPolicy 같은 공통 구조를 바꿀 때 모든 파일을 함께 수정해야 한다. V3에서 의미 있는 후보는 Plain YAML, Kustomize, Helm 세 가지다.

| 방식 | 구성 방식 | 장점 | V3 기준 한계·판단 |
| --- | --- | --- | --- |
| Plain YAML | Workload·환경마다 Deployment·Service·HPA YAML을 각각 작성 | 도구와 문법이 가장 단순 | `staging`·`prod`와 API·SSE·Consumer별로 공통 YAML이 빠르게 중복됨 |
| Kustomize | 공통 Base YAML에 환경별 Overlay·Patch 적용 | Kubernetes 기본 도구로 단순한 환경별 차이를 표현하기 좋음 | Workload별 Command·Ingress·HPA·Node 조건처럼 값의 종류가 늘면 Patch 파일이 많아짐 |
| Helm | 공통 Template에 Workload·환경별 values를 넣어 렌더링 | 공통 구조와 개별 값을 분리하고, 공식 Add-on Chart도 같은 방식으로 관리 가능 | Template 조건문을 과도하게 늘리면 Chart 자체가 이해하기 어려워짐 |

V3의 Workload는 기본 Deployment 구조를 공유하면서도 Command·Replica·HPA·Ingress·Node 조건이 다르다. Kustomize도 이를 관리할 수 있지만, V3는 공식 Helm Chart를 제공하는 Add-on과 Application의 배포 방식을 하나로 맞추려 한다. 공통 Template에 Workload·환경별 values를 넣고, Argo CD가 이를 그대로 렌더링·동기화하는 Helm 구조가 더 일관적이다.

> **결정**
>
> V3의 Application 배포 YAML은 **Helm Chart**로 관리한다.
>
> - Application과 Add-on 모두 `Chart + values` 방식으로 관리한다.
> - Argo CD가 별도 변환 과정 없이 같은 방식으로 렌더링·동기화한다.
> - Workload별 Chart를 작게 유지해 하나의 거대한 공통 Template과 복잡한 조건문은 만들지 않는다.

</details>

<details>
<summary><strong>12.3. 배포 책임과 저장소 구조</strong></summary>

Helm Chart를 선택했더라도 모든 YAML을 Cloud·Platform 레포에서 관리할 필요는 없다. Application 팀이 자기 Workload의 실행 값을 관리하고, Cloud·Platform 팀은 여러 Workload가 공유하는 Cluster 기반을 관리해야 변경 책임이 분명해진다.

| 관리 주체 | 관리 범위 |
| --- | --- |
| Application 팀 | 자기 Workload의 Helm Chart·환경별 values·Image Tag |
| Cloud·Platform 팀 | Cilium·ALB Controller·EBS CSI·관측 Add-on, Namespace·RBAC·Cluster 공통 정책 |

`resident-api`·`manager-api`·`sse-connection`·`chat-consumer`의 Chart와 values는 Backend 레포에서 Workload별로 관리한다. `ai-api`·`embedding-service`의 Chart와 values는 별도 AI 레포에서 관리한다.

Application Chart에는 Deployment·Service·HPA·Ingress와 해당 Workload의 `ExternalSecret`처럼 자기 Workload를 실행하기 위한 리소스만 둔다. Namespace, RBAC, Cilium 공통 차단 정책과 Add-on은 Application Chart에 포함하지 않는다.

> **결정**
>
> Application 팀은 자기 레포에서 Workload Helm 설정과 Image Tag를 변경하고, Cloud·Platform 팀은 Cluster 공통 기반을 관리한다. Application 팀은 운영 Cluster에 직접 반영하지 않으며, Git 변경을 Cluster에 동기화하는 방식은 다음 Argo CD 설계에서 정한다.

</details>

<details>
<summary><strong>12.4. Helm·Cloud 레포 기본 구조</strong></summary>

12.1~12.3에서 환경별 차이, Helm 사용 방식, 팀별 책임을 정했다. 이를 실제 Repository 구조로 고정해 Application 배포 설정과 Cluster 공통 기반이 서로 섞이지 않도록 한다. 아래 구조는 설계 기준이며, Template·values의 세부값은 구현 단계에서 작성한다.

#### Backend 레포

```text
backend-repo/
└── deploy/helm/
    ├── charts/
    │   ├── backend-workload/          # API·SSE·Consumer가 재사용하는 Deployment Chart
    │   └── complaint-feedback-batch/  # CronJob 전용 Chart
    └── values/
        ├── staging/
        │   ├── resident-api.yaml
        │   ├── manager-api.yaml
        │   ├── sse-connection.yaml
        │   ├── chat-consumer.yaml
        │   └── complaint-feedback-batch.yaml
        └── prod/
            ├── resident-api.yaml
            ├── manager-api.yaml
            ├── sse-connection.yaml
            ├── chat-consumer.yaml
            └── complaint-feedback-batch.yaml
```

`backend-workload` Chart는 공통 Deployment·Service·Probe Template만 제공한다. 각 Workload는 자신의 values에서 Image Tag, Command, Replica, HPA, Ingress, 자원·Node 조건, `ExternalSecret` 참조를 정한다.

#### AI 레포

```text
ai-repo/
└── deploy/helm/
    ├── charts/
    │   ├── ai-api/                    # 일반 CPU Deployment
    │   └── embedding-service/         # GPU·전용 Node 조건을 가진 Deployment
    └── values/
        ├── staging/
        │   ├── ai-api.yaml
        │   └── embedding-service.yaml
        └── prod/
            ├── ai-api.yaml
            └── embedding-service.yaml
```

`ai-api`와 `embedding-service`는 GPU 요청·Node 배치·업데이트 방식이 달라 별도 Chart로 관리한다.

#### Cloud·Platform 레포

```text
cloud-repo/
├── infra/                              # IaC: EKS·IAM·Managed Add-on·SQS·EventBridge
│   ├── eks/
│   ├── iam/
│   ├── karpenter/
│   └── network/
│
└── kubernetes/                         # Argo CD가 동기화하는 Kubernetes 선언
    ├── bootstrap/
    │   └── root-application.yaml       # 최초 1회 등록하는 시작점
    ├── argocd/
    │   ├── Chart.yaml                  # Argo CD 공식 Chart를 참조하는 Wrapper Chart
    │   └── values.yaml                 # Argo CD 자체 설정값
    ├── argocd-applications/            # Root Application이 읽는 배포 연결 설정
    │   ├── cluster/
    │   │   ├── argocd.yaml             # Argo CD self-managed
    │   │   ├── platform.yaml
    │   │   ├── addons.yaml
    │   │   ├── stateful.yaml
    │   │   └── monitoring.yaml
    │   ├── staging/
    │   │   ├── resident-api.yaml       # Backend 레포 Chart·staging values → staging Namespace
    │   │   ├── manager-api.yaml
    │   │   ├── sse-connection.yaml
    │   │   ├── chat-consumer.yaml
    │   │   └── ai-api.yaml             # AI 레포 Chart·staging values → staging Namespace
    │   └── prod/
    │       ├── resident-api.yaml       # Backend 레포 Chart·prod values → prod Namespace
    │       ├── manager-api.yaml
    │       ├── sse-connection.yaml
    │       ├── chat-consumer.yaml
    │       ├── complaint-feedback-batch.yaml
    │       ├── ai-api.yaml             # AI 레포 Chart·prod values → prod Namespace
    │       └── embedding-service.yaml
    ├── addons/
    │   ├── cilium/                     # Chart.yaml + values.yaml
    │   ├── aws-load-balancer-controller/
    │   ├── karpenter/
    │   └── external-secrets/
    ├── platform/                       # 자체 Chart: Namespace·RBAC·Cilium 공통 정책
    ├── stateful/
    │   ├── rabbitmq/                   # Chart.yaml + values.yaml
    │   └── redis/
    └── monitoring/
        ├── kube-prometheus-stack/      # Chart.yaml + values.yaml
        ├── loki/
        └── alloy/
```

| 경로 | 관리 대상 |
| --- | --- |
| `infra/` | IaC로 생성하는 AWS 자원. EKS·IAM·Managed Add-on·Karpenter SQS를 관리한다. |
| `addons/`·`stateful/`·`monitoring/` | 제품별 Helm Chart. 공식 Chart와 V3 전용 `values.yaml`을 함께 관리한다. |
| `platform/` | Namespace·RBAC·Cilium 공통 정책을 만드는 자체 Chart. 세부 리소스는 구현 전에 확정한다. |
| `bootstrap/` | 최초 한 번 `root-application.yaml`을 Cluster에 등록하는 시작점이다. |
| `argocd-applications/` | Argo CD가 읽는 배포 연결 설정. `cluster/`는 공통 기반, `staging/`·`prod/`는 각 팀 레포의 Chart·values를 해당 Namespace에 연결한다. |

Application Chart와 values는 Backend·AI 레포에만 둔다. Cloud 레포에는 이를 어느 환경에 배포할지만 선언한다.

> **결정**
>
> V3는 Application 레포와 Cloud·Platform 레포를 분리한다. Backend는 공통 Workload Chart를 values별로 재사용하고, AI는 실행 특성에 따라 Chart를 분리한다. AWS 기반 자원은 IaC로, Kubernetes 배포 선언은 Helm·Argo CD로 관리한다.

</details>

</details>

---

<details>
<summary><h2>13. Argo CD 동기화·배포 운영 기준</h2></summary>

12장에서는 Helm Chart의 위치와 Application별 책임 범위를 정했다. 이제 Git의 원하는 상태를 Argo CD가 언제 실제 EKS에 반영할지 정한다. 같은 변경이라도 검증 환경과 실제 사용자 요청을 처리하는 운영 환경에 동일한 반영 규칙을 적용하지 않는다.

<details>
<summary><strong>13.1. 환경별 동기화 정책</strong></summary>

| 환경 | Git 기준 | 동기화 방식 | 이유 |
| --- | --- | --- | --- |
| `staging` | `staging` 브랜치 | CI 성공·PR 병합 뒤 자동 Sync | 변경된 Image Tag·Chart·values를 빠르게 검증한다. |
| `prod` | `main` 브랜치 | OutOfSync 상태로 대기 후 수동 Sync | 실제 API·SSE 요청에 영향을 주므로 staging 결과와 Argo CD diff를 확인한 뒤 반영한다. |

> **결정**
>
> V3는 `staging` Application에 자동 Sync를 적용하고, `prod` Application은 Platform 운영자의 수동 Sync로 반영한다.

</details>

<details>
<summary><strong>13.2. Application 권한 경계</strong></summary>

`AppProject`는 Argo CD Application이 읽을 수 있는 Git 레포, 배포할 수 있는 Cluster·Namespace, 생성할 수 있는 Kubernetes 리소스 종류를 제한하는 Argo CD 내부 경계다. Kubernetes RBAC을 대체하지는 않지만, 잘못된 Application 설정이 다른 환경이나 Cluster 공통 자원을 변경하는 일을 막는다.

| AppProject | 허용 Git 레포 | 배포 범위 | 제한 |
| --- | --- | --- | --- |
| `platform` | Cloud 레포 | `argocd`·`kube-system` 등 운영 Namespace와 허용된 Cluster 범위 리소스 | Cilium·Karpenter·RBAC·Namespace 같은 공통 기반만 관리 |
| `apps-staging` | Backend·AI 레포 | `staging` Namespace | Namespace 범위 Application 리소스만 배포 |
| `apps-prod` | Backend·AI 레포 | `prod` Namespace | Namespace 범위 Application 리소스만 배포 |

Backend·AI Application은 `Deployment`·`Service`·`HPA`·`Ingress`처럼 자기 Workload에 필요한 Namespace 리소스만 생성한다. `Namespace`, `ClusterRole`, `NodePool`처럼 Cluster 전체에 영향을 주는 리소스는 `platform`만 관리한다.

> **결정**
>
> V3는 `platform`, `apps-staging`, `apps-prod` AppProject를 분리한다. Application 팀의 Chart는 자기 환경 Namespace 안에서만 배포하고, Cloud·Platform 팀만 Cluster 공통 리소스를 변경한다.

</details>

<details>
<summary><strong>13.3. 검증 Image Tag의 prod 승격</strong></summary>

prod에서는 새 이미지를 다시 빌드하지 않는다. staging에서 배포·검증한 동일 Image Tag만 `main` 브랜치의 prod values로 옮긴다.

```text
CI 이미지 빌드 · ECR Push · 고유 Tag 생성
        ↓
CI가 staging values의 Image Tag 변경 PR 생성
        ↓
staging PR 병합 · staging 자동 Sync
        ↓
기본 API·SSE 동작 확인
        ↓
같은 Tag를 main의 prod values에 반영하는 PR
        ↓
main 병합 · prod OutOfSync
        ↓
Platform 운영자 수동 Sync
```

> **결정**
>
> CI는 변경 불가 Image Tag를 생성한다. staging 검증을 통과한 동일 Tag만 prod values에 반영하며, prod에서는 해당 Tag를 다시 빌드하지 않는다.

</details>

<details>
<summary><strong>13.4. Rollback·상태 불일치 대응</strong></summary>

Argo CD 배포의 기준은 Git에 선언된 상태다. 문제가 생겼을 때 Argo CD 화면에서만 이전 Revision으로 되돌리지 않고, values의 Image Tag 또는 설정을 Git revert로 이전 상태로 복구한다.

| 상황 | 대응 |
| --- | --- |
| staging 배포 문제 | staging values 변경을 revert한다. 자동 Sync가 이전 상태를 반영한다. |
| prod 배포 문제 | prod values 변경을 revert한 PR을 병합하고, Platform 운영자가 이전 상태로 수동 Sync한다. |
| Cluster에서 직접 변경 발생 | Argo CD가 OutOfSync를 표시한다. 긴급 조치가 아니면 Git 선언으로 되돌리고, 긴급 조치라면 원인을 해결한 뒤 Git에도 같은 변경을 반영한다. |
| Sync 실패·Degraded 상태 | Argo CD diff·Event·Pod 상태를 확인하고, 수정 PR을 병합한 뒤 다시 Sync한다. |

> **결정**
>
> V3의 배포와 Rollback은 Git 변경 이력으로 관리한다. Application Workload는 `kubectl apply`로 직접 변경하지 않으며, 긴급 조치도 사후에 Git 선언 상태와 일치시킨다.

</details>

</details>


