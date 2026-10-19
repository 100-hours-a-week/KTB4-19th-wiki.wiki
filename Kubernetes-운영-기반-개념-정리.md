# Kubernetes 운영 기반 개념 정리

이 문서는 V3 Kubernetes 설계 과정에서 확인한 기반 개념과 기술적 사실을 정리하는 참고 문서

관련 설계 문서: [[EKS 기반 Kubernetes Architecture 설계]]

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
