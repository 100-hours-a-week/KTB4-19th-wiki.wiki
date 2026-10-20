# Kubernetes 운영 기반 개념 정리

이 문서는 V3 Kubernetes 설계 과정에서 확인한 기반 개념과 기술적 사실을 정리하는 참고 문서이다.

---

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

V3에서 선택한 접근 방식과 운영자 경로는 [[EKS 기반 Kubernetes Architecture 설계]]의 `Kubernetes API Endpoint 접근 방식`에서 다룬다.

---

## 4. ENI와 CNI

| 용어 | 의미 |
| --- | --- |
| ENI (Elastic Network Interface) | EC2에 붙는 AWS 가상 네트워크 카드. IP와 Security Group을 가질 수 있음 |
| CNI (Container Network Interface) | Pod에 IP를 할당하고 Pod 네트워크를 구성하는 Kubernetes 플러그인 규격 |

Amazon VPC CNI를 사용하면 Worker Node와 Pod가 모두 Customer VPC의 IP 주소 체계를 사용한다.

```text
Customer VPC Private Subnet
└─ Worker Node EC2
   ├─ Node IP
   └─ ENI의 여유 IP
      ├─ Pod A IP
      └─ Pod B IP
```

Amazon VPC CNI는 Pod IP 할당을 담당한다. Calico 또는 Cilium은 CNI 자체를 교체하는 방식으로 사용할 수 있고, Calico를 NetworkPolicy 적용 전용으로 추가해 Amazon VPC CNI의 Pod IP 할당 방식을 유지할 수도 있다.

V3의 CNI·NetworkPolicy 최종 선택은 이후 CNI·핵심 Add-on 설계에서 결정한다.

---

## 5. 네트워크 접근과 Kubernetes 권한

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

## 6. EKS Optimized AMI와 Node 초기화

EKS Optimized AMI는 AWS가 EKS Worker Node 실행에 맞춰 제공하는 EC2 이미지다. Self-managed Node와 Managed Node Group 모두 이 AMI를 사용할 수 있다.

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

EKS Optimized AMI에는 특정 EKS Cluster의 이름, API Endpoint, CA 인증서 정보가 미리 고정되어 있지 않다. 같은 AMI를 여러 EKS Cluster에서 재사용할 수 있어야 하기 때문이다.

AMI에는 Worker Node로 동작하기 위한 공통 구성만 들어 있고, 어느 Cluster의 Node인지에 관한 정보는 EC2 생성 시점에 별도로 전달한다.

AMI 릴리스에는 Kubernetes 버전에 맞는 `kubelet`, `containerd`, Linux kernel 버전과 보안 패치가 포함된다. 따라서 Node 업데이트는 기존 EC2 내부 패키지를 직접 수정하기보다, 새 EKS Optimized AMI로 만든 Node를 생성해 기존 Node를 교체하는 방식으로 진행할 수 있다.

> EKS Optimized AMI는 표준 Worker Node 실행 환경을 제공한다.
>
> 별도 커널 설정, 보안 에이전트, 특수 런타임, GPU 드라이버 등이 필요하면 커스텀 AMI 또는 가속화 AMI를 검토한다.

---

## 7. User Data·Bootstrap·nodeadm

User Data는 EC2 또는 Launch Template에 넣는 초기 실행 설정이다. EC2가 처음 부팅될 때 자동으로 실행되므로, Node마다 SSH로 접속해 Cluster 정보를 직접 입력할 필요가 없다.

```text
Launch Template 또는 Managed Node Group 설정
    ↓
EC2 생성
    ↓
User Data·nodeadm 실행
    ├─ 대상 EKS Cluster 정보 적용
    ├─ Kubernetes API Endpoint·CA 인증서 정보 적용
    ├─ kubelet·containerd 기본 설정 적용
    └─ kubelet 실행
    ↓
EKS Cluster에 Worker Node 등록
    ↓
Kubernetes가 해당 Node에 Pod 배치
```

### User Data

Self-managed Node에서는 Launch Template의 User Data에 Node 초기화 설정을 한 번 정의한다. ASG가 새 EC2를 생성할 때마다 동일한 설정이 자동 적용된다.

Managed Node Group에서는 EKS가 표준 Cluster 등록 설정을 연결한다. 추가 설정이 필요한 경우에는 Launch Template 또는 EKS가 지원하는 NodeConfig 방식으로 전달할 수 있다.

### Bootstrap

Bootstrap은 새 EC2를 EKS Worker Node로 만드는 초기화 과정이다.

| 전달 정보 | 의미 |
| --- | --- |
| Cluster 이름 | 어느 EKS Cluster에 참여할지 식별 |
| Kubernetes API Endpoint | `kubelet`이 Control Plane API Server와 통신할 주소 |
| CA 인증서 정보 | Node가 올바른 EKS API Server인지 TLS로 확인하는 정보 |
| Node Label·Taint | 필요한 경우 Node의 용도와 Pod 배치 제한을 지정 |

Node IAM Role은 Bootstrap 과정에서 생성되는 것이 아니다. EC2를 만들 때 Instance Profile 형태로 먼저 부착되며, Bootstrap·`nodeadm`은 이 IAM Role을 사용해 EKS Cluster에 참여한다.
