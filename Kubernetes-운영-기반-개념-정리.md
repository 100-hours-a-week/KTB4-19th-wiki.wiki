# Kubernetes 운영 기반 개념 정리

이 문서는 V3 Kubernetes 설계 과정에서 확인한 기반 개념과 기술적 사실을 정리하는 참고 문서이다.

---

## 목차

1. [Control Plane과 Worker Node](#control-plane-worker-node)
2. [EKS Control Plane과 X-ENI](#eks-control-plane-x-eni)
3. [Kubernetes API Endpoint](#kubernetes-api-endpoint)
4. [네트워크 접근과 Kubernetes 권한](#network-access-kubernetes-auth)
5. [Managed Node Group: Node 생성·초기화·표준 AMI](#managed-node-group-details)
6. [Cluster Autoscaler와 Karpenter 비교](#cluster-autoscaler-karpenter-comparison)
7. [Karpenter](#karpenter)
8. [EKS Auto Mode Node 접근과 장애 분석](#eks-auto-mode-node-operations)
9. [CNI: Pod IP와 네트워크 경로 구성](#cni-pod-network-path)
10. [Amazon VPC CNI](#amazon-vpc-cni)
11. [Calico](#calico)

---

<a name="control-plane-worker-node"></a>

## 1. Control Plane과 Worker Node

Kubernetes Cluster는 Control Plane과 Worker Node로 나뉜다.

```text
Kubernetes Cluster
├─ Control Plane
│  ├─ API Server
│  ├─ Scheduler
│  ├─ Controller Manager
│  └─ etcd
└─ Worker Node
   └─ Pod
      ├─ API
      ├─ SSE
      └─ Worker·배치
```

| 구성요소 | 역할 |
| --- | --- |
| API Server | `kubectl`, kubelet, Controller의 Kubernetes API 요청을 처리 |
| Scheduler | 새 Pod를 어느 Worker Node에 배치할지 결정 |
| Controller Manager | 선언된 상태와 실제 상태가 같아지도록 Controller를 실행 |
| etcd | Pod·Deployment·Service 등 Kubernetes Cluster 상태를 저장 |
| kubelet | Worker Node에서 Pod를 실제로 실행하고 상태를 API Server에 보고 |
| kube-proxy | Service 요청을 Pod로 전달하기 위한 Node 네트워크 규칙 처리 |

EKS에서는 API Server·Scheduler·Controller Manager·etcd의 실행, 고가용성, Control Plane 구성요소 교체를 AWS가 관리한다. 반면 Worker Node의 실행 방식, Pod 배치, 자원·확장 정책은 우리 팀이 설계한다.

`kubeadm`으로 직접 구성할 때는 Control Plane Node에서 일반 Pod도 실행하도록 설정할 수 있다. 하지만 EKS Control Plane은 AWS Managed VPC에 있으므로, 그 안에 Application Pod나 Worker Node를 직접 올릴 수 없다.

---

<a name="eks-control-plane-x-eni"></a>

## 2. EKS Control Plane과 X-ENI

EKS Control Plane은 AWS가 관리하는 별도 VPC에서 실행된다. 사용자는 Control Plane 내부 EC2, Subnet, etcd 구성 등을 직접 조회하거나 변경할 수 없다.

EKS는 Control Plane과 사용자 VPC의 Worker Node가 통신할 수 있도록, Cluster 생성 시 지정한 Customer VPC Subnet에 관리형 ENI를 생성한다. 이 ENI는 다음 두 이름으로 표현된다.

| 표현 | 의미 |
| --- | --- |
| EKS-owned ENI | EKS가 생성·관리하는 ENI라는 뜻 |
| Cross-account ENI (X-ENI) | AWS가 운영하는 EKS Control Plane 계정과 사용자 VPC 사이의 연결이라는 뜻 |

두 표현은 보통 같은 Control Plane 연결용 ENI를 가리킨다. Pod IP를 할당하는 Worker Node ENI와는 다른 구성요소다.

```text
Customer VPC                                      AWS Managed VPC
Worker Node ── X-ENI ─────────────────────────→  EKS Control Plane
```

---

<a name="kubernetes-api-endpoint"></a>

## 3. Kubernetes API Endpoint

Kubernetes API Endpoint는 `kubectl`, kubelet, Controller 등이 API Server와 통신하는 Cluster 관리용 주소다. 일반 사용자의 서비스 요청은 ALB를 통해 Application Pod로 들어오므로 Kubernetes API Endpoint와 관계없다.

| Endpoint 방식 | 외부 운영자 `kubectl` | Worker Node의 API Server 통신 |
| --- | --- | --- |
| Public만 사용 | 인터넷 경로로 직접 접근 | Public Endpoint까지 NAT·인터넷 경로 사용 가능 |
| Public + Private | Public Endpoint로 직접 접근 | Private Endpoint를 통해 VPC 내부 경로 사용 |
| Private만 사용 | VPC 내부 경로가 필요 | Private Endpoint를 통해 VPC 내부 경로 사용 |

Private Endpoint를 활성화하면 EKS가 관리하는 Private Hosted Zone이 Cluster API 도메인을 X-ENI의 Private IP로 해석한다.

```text
Worker Node 또는 VPC 내부 운영자
    ↓ <cluster-id>.eks.amazonaws.com DNS 조회
Private Hosted Zone
    ↓
X-ENI Private IP
    ↓
EKS Control Plane
```

---

<a name="network-access-kubernetes-auth"></a>

## 4. 네트워크 접근과 Kubernetes 권한

VPC 내부에 도달할 수 있는 네트워크 권한과 Kubernetes 안에서 리소스를 조작할 권한은 다른 계층이다.

```text
Client VPN
→ VPC 내부 네트워크에 도달할 수 있는가?

EKS Access Entry · Access Policy · Kubernetes RBAC
→ Cluster 안에서 무엇을 조회·변경할 수 있는가?
```

| 구성요소 | 역할 |
| --- | --- |
| Client VPN | 운영자 PC가 VPC 내부 Private 리소스에 도달하는 네트워크 경로 제공 |
| IAM | AWS에서 운영자의 신원을 인증하고 AWS API 권한을 부여 |
| EKS Access Entry | IAM 사용자·Role을 EKS Cluster 접근 주체로 등록 |
| EKS Access Policy | AWS가 제공하는 Kubernetes 권한 묶음을 Cluster 또는 Namespace 범위로 연결 |
| Kubernetes RBAC | 특정 Resource와 동작(`get`, `list`, `patch`, `delete` 등) 단위로 세밀하게 제한 |

EKS Access Policy는 `View`, `Edit`, `Admin`, `ClusterAdmin`처럼 미리 정의된 권한 묶음이다. Namespace 전체 조회·관리 같은 범위에는 사용할 수 있지만, 특정 Deployment만 수정하거나 Secret 조회를 별도로 차단하는 수준의 세밀한 통제는 Kubernetes RBAC으로 설계한다.

Access Policy와 RBAC을 함께 부여하면 권한은 합쳐진다. 따라서 세밀한 RBAC 제한이 필요한 역할에 넓은 Access Policy를 함께 부여하지 않는다.

---

<a name="managed-node-group-details"></a>

## 5. Managed Node Group: Node 생성·초기화·표준 AMI

Managed Node Group은 EKS가 Node 생성·등록·교체 절차를 관리하고, Platform 팀은 어떤 Node를 어떤 기준으로 쓸지 결정하는 방식이다. 이때 표준 EKS Optimized AMI, Node IAM Role, Bootstrap이 어떻게 연결되는지 알아야 Managed Node Group의 관리 범위가 명확해진다.

EKS Optimized AMI는 AWS가 EKS Worker Node 실행에 맞춰 제공하는 EC2 이미지다. Self-managed Node도 사용할 수 있지만, Managed Node Group에서는 EKS가 이 표준 실행 환경을 기준으로 Node 생명주기 절차를 지원한다.

```text
EKS Optimized AMI
├─ Amazon Linux 2023 OS·Linux kernel
├─ containerd
├─ kubelet
├─ AWS IAM Authenticator
└─ nodeadm
```

| 구성요소 | 역할 |
| --- | --- |
| Amazon Linux·Linux kernel | Worker Node의 운영체제와 기본 OS 환경 |
| `containerd` | Pod 안의 컨테이너 이미지를 받고 실제로 실행하는 런타임 |
| `kubelet` | Node에서 Pod를 실행하고 EKS API Server에 상태를 보고하는 에이전트 |
| AWS IAM Authenticator | EC2에 부착된 IAM Role을 이용해 EKS 인증에 참여 |
| `nodeadm` | 부팅 과정에서 Node 기본 설정과 Cluster 등록 준비를 처리하는 EKS 도구 |

`containerd`는 Kubernetes 표준 CRI를 따르는 컨테이너 런타임이므로 일반적인 Kubernetes Workload와는 대체로 호환된다. 다만 실제 Node 운영에서는 `kubelet` 버전, `containerd` 설정, cgroup 드라이버, Linux 보안 패치가 함께 맞아야 한다. EKS Optimized AMI의 의미는 `containerd` 하나를 제공하는 데 있지 않고, AWS가 검증한 이 실행 조합을 함께 제공하는 데 있다.

Linux kernel은 OS가 CPU·Memory·파일시스템·네트워크 장치와 컨테이너 격리를 처리하는 가장 아래 계층이다. 표준 EKS Optimized AMI에서는 AMI 계열이 포함한 Amazon Linux kernel과 기본 설정을 사용한다. 팀이 보통 kernel 버전을 직접 고르지는 않는다.

| 요구사항 | 검토할 AMI·Kernel 방향 |
| --- | --- |
| 일반 API·SSE·Worker | 표준 EKS Optimized AMI의 기본 kernel 사용 |
| NVIDIA GPU·AI 가속기 | GPU 드라이버가 포함된 Accelerated EKS Optimized AMI 검토 |
| 특수 네트워크 드라이버·Host 보안 에이전트·별도 kernel 설정 | Custom AMI 또는 별도 Node Group 검토 |

EKS Optimized AMI에는 특정 EKS Cluster의 이름, API Endpoint, CA 인증서 정보가 미리 고정되어 있지 않다. 같은 AMI를 여러 EKS Cluster에서 재사용할 수 있어야 하기 때문이다.

AMI에는 Worker Node로 동작하기 위한 공통 구성만 들어 있고, 어느 Cluster의 Node인지에 관한 정보는 EC2 생성 시점에 별도로 전달한다.

AMI 릴리스에는 Kubernetes 버전에 맞는 `kubelet`, `containerd`, Linux kernel 버전과 보안 패치가 포함된다. 따라서 Node 업데이트는 기존 EC2 내부 패키지를 직접 수정하기보다, 새 EKS Optimized AMI로 만든 Node를 생성해 기존 Node를 교체하는 방식으로 진행할 수 있다.

> EKS Optimized AMI는 표준 Worker Node 실행 환경을 제공한다.
>
> 별도 kernel 설정, 보안 에이전트, 특수 런타임, GPU 드라이버 등이 필요하면 Custom AMI 또는 Accelerated AMI를 검토한다.

### CNI·NetworkPolicy 선택권

Managed Node Group에서 표준 EKS Optimized AMI를 쓴다고 해서 Amazon VPC CNI만 사용해야 하는 것은 아니다. AMI는 Node 실행 환경이고, CNI는 Pod 네트워크를 구성하는 별도 Add-on이기 때문이다.

| 선택 | 의미 |
| --- | --- |
| Amazon VPC CNI만 사용 | Pod IP를 VPC IP·ENI 기반으로 할당 |
| VPC CNI + Calico·Cilium 정책 전용 | IP 할당은 VPC CNI가 맡고, Application 간 통신 제한은 별도 NetworkPolicy 구성요소가 맡음 |
| Calico·Cilium을 주 CNI로 사용 | Pod IP 할당과 네트워크 정책을 대체 CNI가 함께 담당 |

따라서 Managed Node Group은 Node의 생성·업데이트 절차를 EKS에 맡기면서도, CNI와 NetworkPolicy 구현 방식은 Platform 팀이 선택할 수 있다. 다만 Amazon VPC CNI 외의 주 CNI는 설치·업데이트·장애 분석을 팀 또는 해당 벤더 지원 체계가 담당한다.

---

<a name="user-data-bootstrap-nodeadm"></a>

### User Data·Bootstrap·nodeadm

User Data는 EC2 또는 Launch Template에 넣는 초기 실행 설정이다. EC2가 처음 부팅될 때 자동으로 실행되므로, Node마다 SSH로 접속해 Cluster 정보를 직접 입력할 필요가 없다.

```text
Managed Node Group + EKS Optimized AMI
    ↓
EC2 생성
    ↓
EKS가 표준 Bootstrap 설정 연결
    ├─ 대상 EKS Cluster 정보 적용
    ├─ Kubernetes API Endpoint·CA 인증서 정보 적용
    └─ kubelet 실행
    ↓
EKS Cluster에 Worker Node 등록
    ↓
Kubernetes가 해당 Node에 Pod 배치
```

### User Data

Self-managed Node에서는 Launch Template의 User Data에 Node 초기화 설정을 한 번 정의한다. ASG가 새 EC2를 생성할 때마다 동일한 설정이 자동 적용된다.

Managed Node Group에서 기본 EKS Optimized AMI를 사용하면 EKS가 표준 Cluster 등록용 Bootstrap 설정을 연결한다. 팀이 Cluster 이름·API Endpoint·CA 인증서를 Node마다 직접 넣지 않아도 된다.

다만 Custom AMI, 별도 디스크·보안 Agent, 추가 초기화가 필요하면 Launch Template의 User Data 또는 EKS가 지원하는 NodeConfig 방식으로 팀의 설정을 추가한다.

### Bootstrap

Bootstrap은 새 EC2를 EKS Worker Node로 만드는 초기화 과정이다.

| 전달 정보 | 의미 |
| --- | --- |
| Cluster 이름 | 어느 EKS Cluster에 참여할지 식별 |
| Kubernetes API Endpoint | `kubelet`이 Control Plane API Server와 통신할 주소 |
| CA 인증서 정보 | Node가 올바른 EKS API Server인지 TLS로 확인하는 정보 |
| Node Label·Taint | 필요한 경우 Node의 용도와 Pod 배치 제한을 지정 |

### Node IAM Role과 운영자 권한은 다르다

AWS IAM Authenticator는 운영자가 Node에 SSH·SSM으로 접속하도록 권한을 주는 도구가 아니다. Node에 연결된 **Node IAM Role**을 바탕으로, 새 Node의 `kubelet`이 EKS API Server에 자신의 신원을 인증하고 Worker Node로 등록하는 흐름에 참여한다.

| 접근 주체 | 인증·권한의 목적 |
| --- | --- |
| Node IAM Role | `kubelet`의 Node 등록, EC2·ECR 등 Node 실행에 필요한 AWS API 호출 |
| 운영자 IAM Identity | `kubectl`로 EKS Cluster API에 요청하는 사람의 AWS 인증 |
| EKS Access Entry·RBAC | 인증된 운영자가 Cluster 또는 Namespace에서 조회·변경할 Kubernetes Resource 범위 |
| Pod IAM (IRSA·Pod Identity) | Application Pod가 S3 등 AWS 리소스에 접근할 권한 |

즉 Node가 Cluster에 참여하는 권한, 운영자가 `kubectl`을 사용하는 권한, Pod가 AWS 리소스를 호출하는 권한은 같은 IAM을 쓰더라도 서로 분리해서 설계한다.

---

<a name="cluster-autoscaler-karpenter-comparison"></a>

## 6. Cluster Autoscaler와 Karpenter 비교

Cluster Autoscaler와 Karpenter는 모두 기존 Node에 배치할 수 없는 Pending Pod가 생겼을 때 Cluster의 Node 용량을 늘리는 도구다. 둘 다 HPA·KEDA처럼 Pod 수를 늘리는 도구는 아니다.

```text
HPA·KEDA 또는 Deployment
    ↓ Pod 수 증가
Kubernetes Scheduler
    ↓ 기존 Node에 배치 실패
Pending Pod
    ↓
Cluster Autoscaler 또는 Karpenter가 Node 용량 확장
```

### Cluster Autoscaler: 기존 Node Group의 수를 조절

Cluster Autoscaler는 새 Node 유형을 직접 고르지 않는다. 미리 만든 Managed Node Group 또는 Self-managed Node Group의 Auto Scaling Group을 찾아, 해당 ASG의 `desired` Node 수를 `min`과 `max` 범위 안에서 변경한다.

```text
api-node-group
  인스턴스: m 계열
  min 2 / desired 2 / max 10

Pending API Pod
    ↓
Cluster Autoscaler
    ↓
api-node-group ASG의 desired: 2 → 3
    ↓
미리 정한 사양의 EC2 Node 생성
```

`max: 10`은 EC2 Node 10대를 미리 실행한다는 뜻이 아니다. 필요할 때 10대까지 늘릴 수 있는 해당 Node Group의 상한이다. Cluster Autoscaler는 이 상한을 넘어서거나, 별도로 정의하지 않은 사양의 Node를 만들 수 없다.

여러 사양이 필요하면 Node Group도 미리 나눠야 한다.

```text
api-node-group       : 균형형 EC2, min 2 / max 10
sse-node-group       : 메모리 중심 EC2, min 0 / max 10
worker-node-group    : CPU 중심 EC2, min 0 / max 10
gpu-node-group       : GPU EC2, min 0 / max 5
```

### Karpenter: Pending Pod 조건에 맞는 Node를 생성

Karpenter는 ASG의 `desired` 수를 늘리는 대신, Pending Pod의 `requests`, GPU, Label·Taint, AZ, Volume 조건과 NodePool·EC2NodeClass 정책을 함께 확인해 필요한 EC2 Node를 직접 생성한다.

```text
GPU Embedding Pod
  GPU·CPU·Memory·AZ 조건 필요
    ↓
Karpenter가 GPU NodePool 정책 확인
    ↓
조건을 충족하는 EC2 후보 선택·Node 생성
    ↓
Pod 배치
```

| 구분 | Cluster Autoscaler | Karpenter |
| --- | --- | --- |
| 확장 대상 | 기존 Node Group의 ASG `desired` 수 | Pod 조건에 맞춰 새 EC2 Node 생성 |
| 인스턴스 사양 | Node Group을 만들 때 미리 정함 | NodePool 허용 범위 안에서 실행 시점에 선택 |
| GPU·특수 사양 | GPU Node Group을 미리 별도 생성 | GPU NodePool 정책으로 필요한 Pod 발생 시 생성 |
| 용량 상한 | 각 Node Group의 `max` | 각 NodePool의 CPU·Memory 등 `limits` |
| 축소 방식 | ASG 범위 안에서 불필요한 Node 축소 | Consolidation으로 저활용 Node를 재배치·정리 가능 |

### Managed Node Group `max`와 Karpenter `limits`는 역할이 다르다

V3처럼 Cluster Autoscaler 없이 Karpenter를 쓰면, Pending Pod가 생겼다고 Managed Node Group의 `desired` 수가 자동으로 늘어나지 않는다. Karpenter가 별도 EC2 Node를 생성한다.

```text
Managed Node Group
min 2 / desired 2 / max 3
→ API·SSE·Karpenter Controller의 기본 용량과 Update·장애 교체 여유

Karpenter NodePool
limits.cpu / limits.memory / GPU 상한
→ 피크 시 Karpenter가 만들 수 있는 탄력 Node의 총량 제한
```

따라서 Managed Node Group의 `max`는 피크 트래픽 전체를 수용하는 상한이 아니다. 기본 Node Group을 운영자가 조정하거나 Rolling Update·장애 교체를 할 때 필요한 작은 안전선이다. V3의 실제 피크 확장 상한은 NodePool `limits`, VPC Subnet IP·EC2 Service Quotas를 함께 기준으로 관리한다.

---

<a name="karpenter"></a>

## 7. Karpenter

Karpenter는 기존 Node에 배치할 수 없는 Pod를 감지하고, 해당 Pod의 조건을 수용할 EC2 Worker Node를 생성·정리하는 Kubernetes Node 자동 확장 도구다.

Karpenter는 Pod를 어느 Node에 놓을지 결정하는 Scheduler나 Pod 수를 늘리는 HPA를 대체하지 않는다.

| 구성요소 | 역할 |
| --- | --- |
| Deployment | 선언한 기본 Replica 수를 유지 |
| HPA | CPU·메모리·사용자 지표 등을 기준으로 Pod 수를 조절 |
| KEDA | RabbitMQ Queue 대기 건수·Cron 등 이벤트를 기준으로 Pod 수를 조절. 내부적으로 HPA를 활용할 수 있음 |
| Kubernetes Scheduler | 이미 존재하는 Node 중 Pod를 배치할 위치를 결정 |
| Karpenter | Scheduler가 배치하지 못한 Pod를 수용할 새 Node를 생성·정리 |

### Pending Pod에서 Node 생성까지

```text
API 요청량·SSE 연결 수·RabbitMQ Queue 대기 작업 증가
    ↓
HPA·KEDA 또는 Deployment가 Pod 수 증가
    ↓
Scheduler가 기존 Node에 배치 시도
    ↓
CPU·Memory·Taint·AZ 등의 조건을 만족하는 Node가 없음
    ↓
Pod가 Pending(Unschedulable) 상태가 됨
    ↓
Karpenter가 Pod 조건과 NodePool·NodeClass 정책을 함께 확인
    ↓
조건을 만족하는 EC2 Instance를 생성하고 Cluster에 Node로 등록
    ↓
Scheduler가 새 Node에 Pod 배치
```

Karpenter는 실제 CPU 사용률이 아니라 Pod에 선언한 `requests`, `nodeSelector`, Affinity, Toleration, Volume의 AZ 조건 등을 바탕으로 필요한 Node를 계산한다. 따라서 `requests`가 비어 있거나 실제 요구량과 크게 다르면 Node 크기 선택과 비용 효율이 왜곡될 수 있다.

### NodePool: 어떤 Node를 허용할 것인가?

NodePool은 Karpenter가 만들 수 있는 Node의 컴퓨팅·배치·정리 정책이다. Application마다 반드시 하나씩 만드는 리소스가 아니라, 같은 Node 조건을 공유할 수 있는 Workload를 묶는 정책 단위다.

아래는 Worker 성격의 Pod를 수용하는 NodePool을 가정한 학습용 예시다. V3의 최종 값은 아니며, 각 항목의 역할을 보기 위한 예시다.

```yaml
apiVersion: karpenter.sh/v1
kind: NodePool
metadata:
  name: worker
spec:
  template:
    metadata:
      labels:
        workload: worker
    spec:
      nodeClassRef:
        group: karpenter.k8s.aws
        kind: EC2NodeClass
        name: private-compute

      taints:
        - key: workload
          value: worker
          effect: NoSchedule

      requirements:
        - key: karpenter.k8s.aws/instance-category
          operator: In
          values: ["c", "m", "r"]
        - key: karpenter.sh/capacity-type
          operator: In
          values: ["on-demand"]
        - key: topology.kubernetes.io/zone
          operator: In
          values: ["ap-northeast-2a", "ap-northeast-2c"]
        - key: kubernetes.io/arch
          operator: In
          values: ["amd64"]

  limits:
    cpu: "64"
    memory: 128Gi

  disruption:
    consolidationPolicy: WhenEmptyOrUnderutilized
    consolidateAfter: 5m
```

| YAML 항목 | 예시 값 | 의미 |
| --- | --- | --- |
| `metadata.name` | `worker` | NodePool의 이름. Pod가 이 이름을 직접 선택하는 것은 아님 |
| `labels.workload` | `worker` | 새로 생성되는 Node에 붙는 표시. Pod의 `nodeSelector`·Affinity 조건과 연결 가능 |
| `nodeClassRef` | `private-compute` | 이 NodePool이 EC2 생성 시 사용할 EC2NodeClass를 참조 |
| `taints` | `workload=worker:NoSchedule` | Toleration이 없는 일반 API Pod가 Worker Node에 배치되는 것을 차단 |
| `instance-category` | `c`, `m`, `r` | CPU 중심·균형형·메모리 중심 EC2 계열만 후보로 허용 |
| `capacity-type` | `on-demand` | Spot 대신 On-Demand EC2만 생성하도록 제한 |
| `zone` | `2a`, `2c` | 해당 두 AZ에서만 Node 생성 허용 |
| `arch` | `amd64` | AMD64 컨테이너 이미지를 실행할 수 있는 Node만 허용 |
| `limits.cpu` | `64` | 이 NodePool이 생성한 모든 Node의 vCPU 합계가 64를 넘지 않도록 제한 |
| `consolidationPolicy` | `WhenEmptyOrUnderutilized` | 비었거나 다른 Node로 옮겨도 되는 저활용 Node를 정리 후보로 판단 |
| `consolidateAfter` | `5m` | 저활용 상태가 된 직후가 아니라 5분 뒤 정리 검토 |

예를 들어 API와 SSE가 같은 인스턴스 조건·가용성·보안 경계를 공유한다면 하나의 NodePool을 함께 사용할 수 있다. 반대로 Worker가 장시간 CPU를 점유하거나 별도의 Spot 정책·확장 상한이 필요하다면 Worker 전용 NodePool을 분리한다.

Pod가 이 Worker NodePool을 실제로 사용하려면 Label 선택과 Taint 허용을 함께 선언해야 한다.

```yaml
spec:
  nodeSelector:
    workload: worker
  tolerations:
    - key: workload
      operator: Equal
      value: worker
      effect: NoSchedule
  containers:
    - name: worker
      resources:
        requests:
          cpu: "500m"
          memory: "1Gi"
```

`nodeSelector`는 Worker Node를 **선택**하고, `toleration`은 Worker Node의 Taint를 **통과**한다. 두 설정을 함께 두어야 일반 Pod와 Worker Pod의 배치 경계가 명확해진다. `requests`는 Karpenter가 새 Node의 크기를 계산할 때 사용하는 기준이다.

### EC2NodeClass: AWS에서 Node를 어떻게 만들 것인가?

AWS에서 직접 설치하는 Karpenter는 `EC2NodeClass`를 사용한다. 이는 NodePool이 선택한 Node를 AWS 환경에 생성하는 데 필요한 인프라 설정이다. Subnet·Security Group·Node IAM Role·AMI·임시 디스크 같은 설정을 정의한다.

```yaml
apiVersion: karpenter.k8s.aws/v1
kind: EC2NodeClass
metadata:
  name: private-compute
spec:
  role: KarpenterNodeRole-v3

  amiSelectorTerms:
    - alias: al2023@latest

  subnetSelectorTerms:
    - tags:
        karpenter.sh/discovery: v3-eks

  securityGroupSelectorTerms:
    - tags:
        karpenter.sh/discovery: v3-eks

  blockDeviceMappings:
    - deviceName: /dev/xvda
      ebs:
        volumeSize: 80Gi
        volumeType: gp3
        encrypted: true
        deleteOnTermination: true
```

| YAML 항목 | 예시 값 | 의미 |
| --- | --- | --- |
| `role` | `KarpenterNodeRole-v3` | 새 EC2 Node가 EKS에 등록하고 ECR 이미지를 가져오는 데 사용할 Node IAM Role |
| `amiSelectorTerms` | `al2023@latest` | 생성할 Node의 AMI 선택 조건. 예시는 AL2023 EKS Optimized AMI 계열을 가정 |
| `subnetSelectorTerms` | `karpenter.sh/discovery: v3-eks` | 이 태그가 붙은 기존 Private Subnet을 Node 생성 후보로 선택 |
| `securityGroupSelectorTerms` | 같은 태그 | 새 Node에 연결할 기존 Security Group을 선택 |
| `blockDeviceMappings` | `80Gi`, `gp3` | 각 Node에 붙일 Root EBS Volume의 크기·유형·암호화·종료 시 삭제 여부 |

`al2023@latest`는 AMI 선택 방식을 보여 주기 위한 학습용 값이다. 운영 환경에서는 검증한 특정 AMI 릴리스를 고정하고, 개발·스테이징 검증 후 변경하는 방식을 검토한다.

```text
NodePool: Worker용 On-Demand Node는 두 AZ에서 생성
    ↓ 참조
EC2NodeClass: V3 Private Subnet·Node Security Group·IAM Role·AMI·디스크 적용
    ↓
Karpenter: 조건에 맞는 EC2를 생성
```

여러 NodePool이 같은 Private Subnet, Security Group, IAM Role을 공유한다면 하나의 EC2NodeClass를 함께 참조할 수 있다. EC2NodeClass는 Subnet이나 Security Group을 새로 생성하지 않고, VPC 설계에서 이미 만든 자원을 태그나 ID로 선택한다.

### Launch Template과 EC2NodeClass의 역할 차이

둘 다 EC2 Node를 만드는 설정처럼 보이지만, 사용하는 주체와 적용 대상이 다르다.

| 구분 | Launch Template | EC2NodeClass |
| --- | --- | --- |
| 리소스 종류 | AWS EC2 리소스 | Kubernetes 리소스(CRD) |
| 주 사용 주체 | 추가 EC2 설정이 필요한 Managed Node Group의 Auto Scaling Group | 직접 설치한 Karpenter |
| 적용 대상 | Launch Template을 연결한 Managed Node Group의 EC2 Node | Karpenter가 Pending Pod에 대응해 만드는 EC2 Node |
| 설정 범위 | AMI, User Data, 인스턴스 유형, 디스크, Security Group 등 EC2 부팅 사양 | Subnet, Security Group, IAM Role, AMI 선택 조건, 디스크 등 Karpenter Node 인프라 조건 |
| 설정 방식 | AWS Console·CLI·Terraform 등으로 Template 버전 관리 | Kubernetes YAML로 Cluster에 적용 |

```text
Managed Node Group
  기본: EKS 표준 생성·Bootstrap 설정 사용
  추가 설정 필요 시: 우리가 만든 Launch Template 연결
      ↓
  EKS가 ASG를 통해 정해진 Node Group의 EC2를 생성

직접 설치한 Karpenter
  NodePool + EC2NodeClass
      ↓
  Karpenter가 Pending Pod 조건에 맞춰 별도 EC2 Node를 생성
```

Managed Node Group은 `EC2NodeClass`를 읽지 않고, Karpenter는 일반적으로 사용자가 만든 Launch Template을 직접 읽지 않는다. Karpenter는 EC2NodeClass를 바탕으로 EC2 생성에 필요한 내부 설정을 구성한다.

따라서 같은 Cluster에서 Managed Node Group과 Karpenter를 함께 사용하더라도 설정은 공유되지 않는다. 상시 최소 용량을 담당하는 Managed Node Group은 EKS 기본 설정 또는 선택한 Launch Template을 사용하고, Karpenter가 추가로 만든 확장 Node에는 NodePool·EC2NodeClass가 적용된다.

### Node 정리와 Pod 가용성

Pod가 종료되어 빈 Node가 생기거나 여러 Pod를 더 적은 Node로 옮길 수 있으면, Karpenter는 불필요한 Node를 정리하는 Consolidation을 수행할 수 있다.

이 과정은 EC2 비용을 줄이지만 Pod 이동을 수반한다. `PodDisruptionBudget`은 계획된 Node 정리·업데이트 과정에서 한 번에 중단될 수 있는 Pod 수를 제한한다. PDB, Replica 수, NodePool의 `disruption` 정책을 함께 설정해야 가용성과 비용 절감이 충돌하지 않는다.

### 생성되지 않는 경우

Pod 조건과 NodePool·NodeClass 조건의 교집합이 없으면 Karpenter는 Node를 만들 수 없다.

```text
Pod: arm64 필요
NodePool: amd64만 허용
→ Node 생성 불가

Pod: Worker Taint를 허용하지 않음
NodePool: Worker 전용 Taint 설정
→ 해당 NodePool에 배치 불가

NodePool 총 CPU 상한 도달 또는 조건에 맞는 EC2 공급 부족
→ 추가 Node 생성 불가
```

---

<a name="eks-auto-mode-node-operations"></a>

## 8. EKS Auto Mode Node 접근과 장애 분석

EKS Auto Mode의 Node는 일반 EC2처럼 접속해 수정하는 서버가 아니라, AWS가 생성·패치·교체하는 관리형 실행 기반이다. 팀은 Pod와 NodePool·NodeClass 정책을 관리하고, Node 내부 운영은 AWS의 진단 경로를 통해 확인한다.

### 직접 할 수 없는 것과 확인할 수 있는 것

| 구분 | Auto Mode에서 가능한 범위 |
| --- | --- |
| 직접 접속·변경 | SSH·SSM 접속, Host OS 패키지 설치, Custom AMI·User Data·`kubelet` 설정 변경은 불가 |
| Kubernetes 상태 확인 | `kubectl get nodes`, Pod·Node Event, Node Condition으로 Node 상태와 스케줄링 문제 확인 |
| Node 로그·패킷 수집 | `NodeDiagnostic`으로 Node 로그 또는 네트워크 패킷을 수집해 S3에서 확인 |
| 부팅·커널 오류 확인 | EC2 Console Output 조회 |
| kubelet 로그 확인 | `kubectl debug node`로 Debug Pod를 실행해 `journalctl` 등으로 확인 |
| 네트워크 경로 확인 | VPC Reachability Analyzer로 통신 경로 확인 |

따라서 Auto Mode에서도 Node 장애 원인을 전혀 볼 수 없는 것은 아니다. 다만 SSH로 들어가 설정을 바꾸거나 도구를 설치해 해결하는 대신, 진단 결과를 바탕으로 Pod 정책을 수정하거나 Node 교체를 기다리는 운영 모델이다.

### 패치 대신 교체하는 이유와 대가

AWS는 보안 패치와 Node 구성요소 갱신을 기존 Node에 직접 적용하기보다, 새 Node를 만들고 Pod를 옮긴 뒤 기존 Node를 제거하는 방식으로 처리한다. 이렇게 하면 서로 다른 패치 상태의 Node가 오래 남는 문제를 줄이고, 문제가 생긴 Node를 원래 상태로 되돌리는 대신 새 실행 기반으로 교체할 수 있다.

| 교체 기반 운영의 장점 | 함께 고려할 대가 |
| --- | --- |
| OS·Runtime·보안 패치 상태를 새 Node로 통일 | Pod를 옮길 여유 Node 용량이 필요 |
| 불량 Node를 수리하는 절차보다 일관된 교체 절차 사용 | Pod 재시작, 이미지 Pull, 초기화 시간만큼 전환 지연 발생 가능 |
| 오래된 Node에 설정 변경이 누적되는 문제 감소 | SSE처럼 장시간 연결을 가진 Pod는 종료 유예와 재연결 처리가 필요 |
| Node 최대 수명을 두어 오래된 소프트웨어 잔류를 방지 | PDB가 너무 엄격하면 교체가 지연되고, Replica·Pod 분산이 부족하면 서비스 중단 위험 |

즉 Node 교체는 Application 가용성을 자동으로 보장하지 않는다. Replica 수, Readiness Probe, 종료 유예 시간, PDB, Pod 분산을 함께 설계해야 교체 중에도 사용자 요청을 계속 처리할 수 있다.

---

<a name="cni-pod-network-path"></a>

## 9. CNI: Pod IP와 네트워크 경로 구성

| 용어 | 의미 |
| --- | --- |
| CNI (Container Network Interface) | Pod 생성 시 IP·네트워크 인터페이스·라우팅을 구성하는 Kubernetes 네트워크 플러그인 규격 |
| 네트워크 네임스페이스 | IP·인터페이스·라우팅 테이블을 Pod별로 분리하는 Linux 격리 공간 |
| 네트워크 인터페이스 | 네트워크를 송수신하는 장치. `eth0`은 해당 네트워크 네임스페이스의 첫 번째 Ethernet 인터페이스 이름 |
| veth pair | 서로 연결된 가상 네트워크 인터페이스 쌍. Pod와 Worker Node 네트워크 공간을 연결함 |
| ENI (Elastic Network Interface) | EC2에 붙는 AWS 가상 네트워크 카드. IP와 Security Group을 가질 수 있음 |

Pod는 컨테이너만 격리된 실행 단위가 아니다. 각 Pod는 독립된 네트워크 네임스페이스를 가지며, 자기 IP·라우팅 테이블·네트워크 인터페이스를 사용한다. CNI는 Pod가 Worker Node에 배치될 때 이 네트워크 기반을 구성한다.

### Pod는 어떻게 독립된 네트워크 공간을 가지는가?

Worker Node는 기본 네트워크 네임스페이스를 하나 가진다. 새 Pod가 만들어지면 kubelet의 요청으로 Container Runtime이 Pod 전용 네트워크 네임스페이스를 준비하고 CNI를 호출한다. Pod별 네트워크 네임스페이스가 분리되어 있으므로, 여러 Pod가 모두 자기 첫 번째 인터페이스를 `eth0`이라고 불러도 이름이 충돌하지 않는다.

```text
Pod A 네트워크 네임스페이스  → eth0
Pod B 네트워크 네임스페이스  → eth0
Pod C 네트워크 네임스페이스  → eth0
```

Pod A는 자기 네트워크 네임스페이스 안의 IP·`eth0`·라우팅 규칙만 볼 수 있다. Pod B의 인터페이스나 라우팅 테이블에는 직접 접근할 수 없다.

### Pod와 Worker Node는 어떻게 연결되는가?

CNI는 Pod마다 `veth pair`를 하나 만든다. 한쪽 끝은 Pod 네트워크 네임스페이스로 옮겨 `eth0`이라는 이름을 붙이고, 다른 한쪽 끝은 Worker Node 네트워크 네임스페이스에 남긴다. 따라서 Node에서는 Pod 수만큼 `veth-*` 인터페이스가 보일 수 있다.

```text
Worker Node 네트워크 네임스페이스
├─ eth0       : Node 자체의 기본 네트워크 인터페이스
├─ veth-a     : Pod A의 eth0와 연결
└─ veth-b     : Pod B의 eth0와 연결

Pod A 네트워크 네임스페이스
└─ eth0       : veth-a의 반대편

Pod B 네트워크 네임스페이스
└─ eth0       : veth-b의 반대편
```

Pod가 `eth0`으로 보낸 패킷은 연결된 Node 측 `veth-*`로 전달된다. 이후 Node의 Linux 네트워크 규칙이 패킷을 Node의 기본 네트워크 인터페이스로 전달해 VPC 대상과 통신하게 한다. CNI는 Pod 생성 시 이 인터페이스와 경로를 구성하며, 매 패킷을 대신 전달하는 서버는 아니다.

---

<a name="amazon-vpc-cni"></a>

## 10. Amazon VPC CNI

Amazon VPC CNI는 EKS에서 Pod를 AWS VPC 네트워크에 직접 연결하는 CNI다. Pod는 별도 Overlay 대역이 아니라 Worker Node가 있는 Private Subnet의 VPC Private IP를 받아 통신한다.

### Amazon VPC CNI의 특징

| 특징 | 의미 |
| --- | --- |
| Pod가 VPC Private IP 사용 | Pod가 별도 가상 대역이 아니라 VPC 안의 실제 Private IP를 받음 |
| Overlay 없이 VPC로 통신 | 다른 Node의 Pod IP도 VPC 라우팅으로 직접 찾아감 |
| AWS 구성요소와 직접 연동 | ALB가 Pod IP를 Target으로 등록하고, VPC Route·Security Group·NAT 경로를 그대로 활용 |
| `aws-node`가 Node마다 IP 관리 | `ipamd`가 ENI의 Secondary IP 또는 `/28` Prefix를 확보해 Pod에 배분 |
| EKS NetworkPolicy 연계 | 기능을 활성화하면 Pod Label·Namespace·TCP/UDP 포트 기준 통신을 제한 가능 |

### Pod IP는 어떻게 확보하는가?

각 Worker Node에는 `aws-node` DaemonSet이 실행된다. 이 안의 `ipamd`가 AWS EC2 API를 통해 Node ENI에 Pod용 IP를 미리 확보하고, 새 Pod가 배치될 때 그중 하나를 Pod `eth0`에 할당한다.

| 구분 | 역할 |
| --- | --- |
| Node Primary IP | EC2 Worker Node 자체가 사용하는 기본 IP |
| Secondary IP | ENI에 추가로 붙는 IP. 기본 방식에서 Pod에 할당 가능 |
| Prefix delegation | ENI에 `/28` IP Prefix를 붙이고, 그 안의 IP를 Pod에 할당하는 방식 |
| `aws-node` | 각 Node에서 VPC CNI와 Pod IP 관리를 수행하는 DaemonSet |
| `ipamd` | `aws-node` 안에서 ENI·Secondary IP·Prefix delegation을 확보·관리하는 구성요소 |

```text
Secondary IP 방식
Worker Node ENI
├─ Primary IP       → Node 자체 통신
├─ Secondary IP 1   → Pod A
└─ Secondary IP 2   → Pod B

Prefix delegation 방식
Worker Node ENI
├─ Primary IP       → Node 자체 통신
└─ /28 Prefix 대역 → Pod A·Pod B·Pod C·...에 할당
```

### Pod 간 패킷은 어디로 가는가?

같은 Node의 Pod끼리는 Node 내부의 `veth`와 Linux 라우팅을 통해 통신한다. 다른 Node의 Pod로 가는 패킷은 Node ENI를 거쳐 VPC가 목적지 **Pod IP**까지 라우팅한다.

```text
Pod A (Node A)
  ↓ Pod B의 VPC Private IP가 목적지
Node A ENI
  ↓ VPC 라우팅
Node B ENI
  ↓
Pod B (Node B)
```

따라서 VPC가 인식하는 대상은 Node IP까지만이 아니라 Pod IP까지다. Calico·Cilium 등이 Overlay 방식을 선택한 경우에는 VPC가 상대 Node IP까지 전달하고, CNI가 Node 사이 터널을 통해 목적지 Pod로 보낼 수 있다.

### 네트워크 정책은 별도 기능이다

Amazon VPC CNI의 기본 역할은 Pod IP와 통신 경로 구성이다. Pod Label·Namespace·TCP/UDP 포트를 기준으로 통신을 제한하려면 EKS NetworkPolicy 기능을 활성화하고 `NetworkPolicy` 리소스를 적용한다.

---

<a name="calico"></a>

## 11. Calico

### Calico의 역할과 구성요소

Calico는 Kubernetes Pod 네트워크를 직접 구성할 수 있는 CNI다. Calico를 주 CNI로 사용하면 Pod IP 할당과 Node 간 통신 경로 구성을 Calico가 담당한다. NetworkPolicy 기능도 제공하지만, 정책 종류와 적용 방식은 뒤에서 별도로 다룬다.

```text
Kubernetes API
      │ Pod·Node·Namespace 상태 변화
      ▼
calico-kube-controllers Deployment
      │ Cluster 상태 동기화
      ▼
calico-node DaemonSet
      │ 각 Worker Node의 네트워크 구성 적용
      ▼
Pod 네트워크
```

| 구성요소 | 형태 | 실행 위치 | 역할 |
| --- | --- | --- | --- |
| `calico-node` | DaemonSet | 모든 Worker Node | 해당 Node의 Pod 네트워크 경로와 정책 규칙을 적용 |
| `calico-kube-controllers` | Deployment | Replica 수만큼 선택된 Node | Kubernetes API의 Pod·Node·Namespace 상태를 보고 Calico 상태를 동기화 |
| Calico CNI plugin | Node의 CNI 실행 프로그램 | Pod가 생성되는 Worker Node | Pod 생성 시 호출되어 네트워크 설정을 수행 |

`calico-node` DaemonSet은 Worker Node마다 `calico-node` Pod를 하나씩 만든다. `calico-kube-controllers`는 모든 Node에 필요하지 않은 중앙 동기화 역할이므로 Deployment로 실행된다. 반면 Calico CNI plugin은 계속 실행되는 Pod가 아니라, kubelet·Container Runtime이 새 Pod의 Pod Sandbox를 준비할 때 호출하는 Node의 실행 프로그램이다.

```text
새 Pod를 Node A에 생성
    ↓
Container Runtime이 Pod Sandbox 준비
    ↓
Calico CNI plugin 실행
    ↓
Pod 네트워크 설정 완료
```

### Calico는 Pod IP를 어떻게 나누는가?

Calico는 Worker Node ENI에서 Pod IP를 받아 오지 않는다. 대신 `IPPool`에 정의한 Pod IP 범위에서 Node별 IP Block을 나누고, 각 Node가 자기 Block 안의 IP를 Pod에 할당한다.

```text
Calico IPPool: 172.16.0.0/16
        ↓
Node별 IP Block 할당
        ↓
Node A: 172.16.0.0/26        Node B: 172.16.0.64/26
        ↓                           ↓
Pod A: 172.16.0.1/32          Pod C: 172.16.0.65/32
Pod B: 172.16.0.2/32
```

| 구분 | 의미 |
| --- | --- |
| `IPPool` | Calico가 Cluster의 Pod에 할당할 수 있도록 정의한 전체 IP 범위 |
| Node IP Block | `IPPool`에서 특정 Node가 Pod IP를 배정하도록 맡은 IP 묶음 |
| Pod IP `/32` | Node가 Block 안에서 Pod 하나에 할당한 단일 IP. Node 내부에서는 이 IP를 해당 Pod의 `cali*` veth로 보내는 경로로 사용 |

예를 들어 Node A가 `172.16.0.0/26` Block을 받으면, Node A에 생성되는 Pod는 이 범위 안에서 하나씩 IP를 받는다. `/26`은 Node A가 사용할 수 있는 Pod IP 묶음이고, `/32`는 그중 Pod 하나를 정확히 가리키는 주소다.

Node별 IP Block은 Pod가 처음 배치될 때 필요에 따라 확보된다. Block이 너무 크면 Node당 남는 IP가 많아져 IPPool이 조각날 수 있고, 너무 작으면 Node가 더 자주 새 Block을 확보하고 관리해야 한다. 따라서 실제 Block 크기는 Calico를 주 CNI로 선택한 뒤 Node당 예상 Pod 수와 Cluster 규모를 기준으로 정한다.

Amazon VPC CNI와 Pod IP 출처가 다르다.

| 구분 | Amazon VPC CNI | Calico를 주 CNI로 사용할 때 |
| --- | --- | --- |
| Pod IP 출처 | Worker Node ENI의 Secondary IP 또는 Prefix | Calico `IPPool` |
| IP를 Node에 준비하는 구성요소 | `aws-node` 안의 `ipamd` | Calico IPAM |
| Pod IP 대역 | VPC Subnet 대역 | Calico가 정의한 Pod IP 대역 |

### 다른 Node의 Pod에는 어떻게 전달하는가?

Calico는 Pod IP Block과 Node의 연결 정보를 바탕으로, 목적지 Pod가 어느 Node에 있는지에 대한 경로를 각 Worker Node의 Linux 라우팅 테이블에 구성한다. `calico-node`는 Pod·Node 변화에 맞춰 이 경로를 최신 상태로 유지하고, 실제 패킷은 Linux 네트워크가 해당 경로를 따라 전달한다.

```text
Node A의 Pod A                               Node B의 Pod B

Pod A eth0
    ↓
Node A의 cali-A veth
    ↓
Linux 라우팅 규칙
"172.16.0.64/26은 Node B에 있음"
    ↓
Node A에서 Node B로 전달
    ↓
Node B의 Linux 라우팅 규칙
"172.16.0.65/32는 cali-B veth 뒤에 있음"
    ↓
Node B의 cali-B veth → Pod B eth0
```

같은 Node에 있는 Pod끼리는 Node 밖으로 나가지 않는다. Node의 Linux 라우팅이 출발 Pod의 `cali*` veth에서 목적지 Pod의 `cali*` veth로 바로 전달한다.

위 흐름에서 Node A가 Node B까지 패킷을 보내는 방식은 Calico 네트워크 모드에 따라 달라진다. 다음에서 BGP 직접 라우팅, VXLAN Overlay, IP-in-IP Overlay를 구분한다.

<a name="calico-bgp"></a>

### BGP 직접 라우팅

BGP(Border Gateway Protocol)는 네트워크 장비가 IP 대역의 경로를 서로 알리는 표준 라우팅 규약이다. Calico는 BGP를 사용해 각 Node가 담당하는 Pod IP Block의 위치를 다른 Node에 알릴 수 있다. 즉 BGP는 Calico가 만든 기능이 아니라, Calico가 Node 간 경로 공유에 활용할 수 있는 방식이다.

```text
Node A
Node IP: 10.0.1.10
Pod IP Block: 172.16.0.0/26

Node B
Node IP: 10.0.2.10
Pod IP Block: 172.16.0.64/26
```

Node B는 BGP로 Node A에 다음 경로를 광고한다.

```text
"172.16.0.64/26 대역은 내가 담당한다.
 이 대역으로 가는 패킷은 Node B(10.0.2.10)로 보내라."
```

Node A는 이 정보를 받아 Linux 라우팅 테이블에 경로를 등록한다.

```text
목적지 Pod IP 대역: 172.16.0.64/26
다음 홉: Node B (10.0.2.10)
```

따라서 Node A의 Pod가 `172.16.0.65`로 요청하면, Linux는 이 IP가 `172.16.0.64/26` 대역에 포함된 것을 확인하고 Node B 방향으로 패킷을 보낸다. Node B는 자기 Node 안의 `/32 → cali* veth` 경로를 따라 목적지 Pod에 전달한다.

```text
Pod A (172.16.0.1)
    ↓
Node A Linux 라우팅
    ↓  Pod IP 패킷을 그대로 전달
Node A eth0 → Node B eth0
    ↓
Node B Linux 라우팅
    ↓
Pod B (172.16.0.65)
```


