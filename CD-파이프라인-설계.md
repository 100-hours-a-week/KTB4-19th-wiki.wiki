## 설계 진행 흐름

`01 CD 도입과 설계 기준` → `02 배포 대상 선택` → `03 운영 환경 반영 방식` → `04 운영 환경 접근 방식` → `05 배포 성공 확인` → `06 배포 실패 처리 및 Rollback` → `07 배포 권한 구성 정리` → `08 최종 CD Pipeline`

---

## 1. CD 도입과 설계 기준

### 현재 배포 상황 정리

현재 프로젝트는 **초기 V1 단계**이며,  
실제 사용자 피드백에 따라 기능 수정과 Bug Fix가 반복될 가능성이 높다.

| 구분 | 현재 상황 |
|---|---|
| **서비스 규모** | 전체 가입자 약 145명, MAU 약 64명으로 초기 트래픽이 낮음 |
| **서비스 특성** | 민원 및 생활 문의 중심 서비스 |
| **운영 구조** | EC2 1대 + Docker Compose |
| **배포 중단** | 짧은 서비스 중단을 허용하며, V1에서는 무중단 배포를 고려하지 않음 |
| **기본 배포 시간대** | 사용자가 적은 새벽 시간대를 기본으로 배포 |
| **긴급 배포** | 핵심 기능 장애, 데이터 문제, 보안 문제 발생 시 시간대와 관계없이 배포 |
| **변경 특성** | 사용자 피드백에 따른 기능 수정과 Bug Fix가 반복될 가능성이 높음 |
| **팀 구성** | 풀스택 3명, AI 2명, 클라우드 담당자 1명 |

현재 서비스는 사용자 규모와 트래픽이 작고,  
민원 및 생활 문의 중심이기 때문에 짧은 서비스 중단이 치명적인 영향을 주는 구조는 아니다.

따라서 앞선 인프라 설계에서도 별도의 무중단 배포 구조를 구성하지 않고,  
Docker Compose를 이용한 Container 교체 과정에서 발생할 수 있는 짧은 중단을 허용하기로 하였다.

또한 일반적인 기능 개선이나 Bug Fix는 즉시 운영에 반영해야 할 필요성이 크지 않기 때문에  
사용자가 적은 새벽 시간대를 기본 배포 시간대로 사용한다.

다만 핵심 기능 장애, 데이터 문제, 보안 문제처럼  
다음 배포 시간까지 기다리기 어려운 상황에서는 시간대와 관계없이 긴급 배포할 수 있어야 한다.

---

### CD가 현재 V1에 필요한가?

현재 서비스 규모만 보면  
클라우드 담당자가 운영 서버에 직접 접근하여 **수동으로 배포하는 방식으로도 운영은 가능하다.**

또한 일반적인 변경사항은 사용자가 적은 새벽 시간대에 모아서 배포하기 때문에,  
코드 변경 빈도에 비해 실제 운영 배포 빈도는 높지 않을 수 있다.

따라서 현재 V1에서 CD를 도입해야 하는 이유를  
단순히 **"배포가 자주 발생하기 때문"**이라고 보기는 어렵다.

다만 실제 운영 배포에는 다음과 같은 반복 작업이 발생한다.

`배포할 SHA 결정 → 운영 환경 반영 → Image Pull / Artifact 배포 → Container 교체 → 상태 확인`

이 작업을 수동으로 유지할 경우 더 큰 문제는  
**배포 주체가 클라우드 담당자 1명에게 집중될 수 있다는 점**이다.

| 구분 | 수동 배포 시 문제 |
|---|---|
| **담당자 의존성** | 운영 배포가 클라우드 담당자 1명에게 집중될 수 있음 |
| **운영 서버 접근** | 다른 팀원이 배포하려면 Production EC2 접근 권한을 추가로 부여해야 함 |
| **긴급 배포** | 담당자가 바로 대응하지 못하면 수정이 완료되어도 운영 반영이 지연될 수 있음 |

즉, 현재 V1에서 CD 도입 여부를 판단하는 핵심 기준은  
**배포 횟수가 아니라, 운영 배포를 특정 담당자와 Production 서버 직접 접근에 계속 의존할 것인가**이다.

---

### CD 도입 판단

현재 V1에서는 **CD를 도입한다.**

CD를 도입하는 가장 큰 이유는  
배포 자체를 빠르게 만들기 위해서라기보다,

**운영 배포를 클라우드 담당자 1명에게 종속시키지 않으면서도  
다른 팀원에게 Production EC2 직접 접근 권한을 넓히지 않기 위해서이다.**

배포 절차를 GitHub Actions Workflow로 자동화하면  
팀원은 운영 서버에 직접 접속하지 않고도  
CI에서 검증된 배포 산출물을 운영 환경에 반영할 수 있다.

또한 긴급 장애 상황에서도  
특정 담당자의 수동 작업을 기다리지 않고 동일한 배포 절차를 사용할 수 있다.

> **결정**
>
> V1에서는 **CD를 도입한다.**
>
> 핵심 목적은  
> **클라우드 담당자 1명에 대한 배포 의존성을 줄이고, Production 서버 직접 접근을 최소화하는 것**이다.
>
> 반복되는 배포 절차는 Workflow로 자동화하여  
> 일반 배포와 긴급 배포 모두 동일한 방식으로 운영할 수 있도록 한다.

---

### Continuous Delivery와 Continuous Deployment 중 어떤 방식이 적합한가?

앞에서 일반 변경은  
**사용자가 적은 새벽 시간대에 모아서 배포한다**는 운영 기준을 정하였다.

따라서 Main Branch에 변경사항이 Merge될 때마다  
운영 환경까지 자동으로 반영하는 **Continuous Deployment는 현재 배포 전략과 맞지 않는다.**

반면 **Continuous Delivery**는  
배포 가능한 상태까지 자동으로 준비하고,  
실제 운영 배포 시점과 배포 대상을 사람이 결정할 수 있다.

이는 현재 V1의 운영 방식과 잘 맞는다.

- 일반 변경 → 새벽 시간대에 배포
- 긴급 변경 → 필요 시 즉시 배포
- 배포 대상 → 각 구성요소의 Main Commit SHA를 기준으로 사람이 선택

> **결정**
>
> V1에서는 **Continuous Delivery** 방식을 사용한다.
>
> 변경사항은 배포 가능한 상태까지 자동으로 준비하되,  
> **실제 운영 배포 시점과 배포 대상은 사람이 결정한다.**

---

## 2. 배포 대상 선택

앞에서는 V1에서 Continuous Delivery 방식을 사용하여  
배포 가능한 상태까지는 자동으로 준비하되,  
**실제 운영 배포 시점과 배포 대상은 사람이 결정하기로 하였다.**

따라서 CD의 첫 단계에서는  
CI에서 준비된 여러 배포 산출물 중 **무엇을 실제 운영 환경에 반영할지 결정해야 한다.**

현재 Frontend, Backend, AI, Cloud는 서로 다른 Repository로 분리되어 있으며,  
각 Repository의 변경사항이 항상 동시에 배포되어야 하는 것은 아니다.

따라서 먼저  
**어떤 구성요소를 배포할지와, 해당 구성요소의 어떤 Main Commit을 배포 대상으로 선택할지 정한다.**

---

### 어떤 구성요소를 배포할까?

현재 Frontend, Backend, AI, Cloud는 서로 다른 Repository로 분리되어 있으며,  
각 구성요소의 변경사항이 항상 동시에 발생하는 것은 아니다.

예를 들어 Backend의 Bug Fix만 발생한 경우에는  
Frontend나 AI까지 함께 배포할 필요가 없다.

따라서 V1에서는  
**변경된 구성요소만 독립적으로 배포하는 것을 기본으로 한다.**

### 여러 구성요소가 함께 변경되는 경우

반면 하나의 기능 변경이 여러 구성요소에 걸쳐 있는 경우에는  
관련된 구성요소를 함께 배포해야 할 수 있다.

현재 팀은 다음과 같은 소규모 구성이다.

| 역할 | 인원 |
|---|---:|
| **풀스택 개발** | 3명 |
| **AI 개발** | 2명 |
| **클라우드 / 인프라** | 1명 |

현재 규모에서는 여러 Repository에 걸친 변경사항이 발생하더라도  
개발 과정에서 **어떤 구성요소가 함께 변경되었는지 팀 내에서 직접 공유하고 확인할 수 있는 수준**이다.

현재 팀 규모에서는 여러 Repository에 걸친 변경 관계를 팀 내 소통으로 확인할 수 있으므로, 별도의 통합 Release 관리 구조를 추가하지 않는다.

대신 다음과 같은 방식으로 처리한다.

```mermaid
flowchart LR

    A["여러 Repository에 걸친 변경 발생"]
    B["팀 내에서 함께 배포할 구성요소 확인"]
    C["각 구성요소의 Main Commit SHA 선택"]
    D["각 Repository의 CD 워크플로우를 각각 실행"]

    A --> B --> C --> D
```

즉, 현재 V1에서는  
**팀 내 소통을 통해 함께 배포해야 하는 구성요소를 확인하고,  
각 Repository에서 필요한 CD Workflow를 각각 실행한다.**

> **결정**
>
> V1에서는 **구성요소별 독립 배포를 기본으로 한다.**
>
> 여러 구성요소가 하나의 기능 변경에 함께 포함된 경우에는  
> 현재 소규모 팀의 직접적인 소통을 통해 함께 배포해야 할 대상을 확인한다.
>
> 이후 함께 배포해야 하는 구성요소의 Main Commit SHA를 확인하고,
> 각 Repository의 CD Workflow를 각각 실행하여 운영 환경에 반영한다.

---

### 어떤 Main Commit을 배포할까?

앞선 CI 설계에서는 Main Branch에 Merge된 최종 Commit을 기준으로  
배포 가능한 산출물을 생성하고 보관하기로 하였다.

- Frontend → Main Commit SHA 기준 GitHub Actions Artifact
- Backend → Main Commit SHA Tag Docker Image → Amazon ECR
- AI → Main Commit SHA Tag Docker Image → Amazon ECR

따라서 CD에서는 새로운 배포 Version을 다시 만들기보다,  
**CI에서 이미 생성된 Main Commit SHA 기준 산출물 중 실제 운영에 반영할 대상을 선택한다.**

Main Branch에 여러 변경사항이 Merge되면  
각 Repository에는 여러 개의 Main Commit SHA 기준 배포 산출물이 생성될 수 있다.

이때 배포 대상을 정하는 방식은 다음 두 가지로 볼 수 있다.

| 방식 | 특징 |
|---|---|
| **최신 Main 자동 선택** | 항상 가장 최근 Main Commit의 산출물을 배포 |
| **Main Commit SHA 직접 선택** | 실제 배포 시점에 사람이 필요한 SHA를 선택하여 배포 |

현재 V1에서는 일반 변경사항을 새벽 시간대에 모아서 배포하며,  
여러 구성요소가 하나의 기능 변경에 함께 포함되는 경우에는  
**각 구성요소의 배포 조합을 확인해야 할 수 있다.**

따라서 항상 최신 Main Commit을 자동으로 선택하기보다,  
**실제 배포 시점에 사람이 Main Commit SHA를 선택하는 방식으로 운영한다.**

> **결정**
>
> V1에서는 CI에서 생성된 **Main Commit SHA 기준 산출물을 배포 대상으로 사용한다.**
>
> 실제 배포 시점에는 사람이 배포할 Main Commit SHA를 선택하며,  
> 여러 구성요소를 함께 배포해야 하는 경우에는
> 각 Repository에서 사용할 Main Commit SHA를 미리 확인한 뒤 해당 CD Workflow를 각각 실행한다.

---

## 3. 운영 환경 반영 방식

앞에서는 실제 운영에 반영할 구성요소와  
각 구성요소의 Main Commit SHA를 사람이 선택하는 방식으로 배포 대상을 정하기로 하였다.

이제부터는 선택한 배포 산출물을  
**각 구성요소의 운영 구조에 맞게 실제 운영 환경에 어떻게 반영할지 결정한다.**

현재 구성요소별 운영 구조는 다음과 같다.

| 구성요소 | 배포 산출물 | 운영 환경 |
|---|---|---|
| **Frontend** | Main Commit SHA 기준 GitHub Actions Artifact | S3 |
| **Backend** | Main Commit SHA Tag Docker Image | EC2 + Docker Compose |
| **AI** | Main Commit SHA Tag Docker Image | EC2 + Docker Compose |
| **Cloud** | Docker Compose / Nginx 설정 | EC2 |

따라서 모든 구성요소를 동일한 방식으로 배포하기보다,  
**각 구성요소의 배포 산출물과 운영 환경에 맞는 반영 방식을 사용한다.**

---

### 선택한 배포 산출물을 운영 환경에 어떻게 반영할까?

Frontend는 정적 Build 결과물을 S3에 반영하고,  
Backend와 AI는 ECR에 저장된 Docker Image를 EC2의 Docker Compose에 반영한다.

Cloud Repo에서는 Docker Compose와 Nginx 설정 자체를 관리하므로,  
해당 설정 변경사항을 EC2 운영 환경에 반영해야 한다.

이를 기준으로 구성요소별 배포 경로를 다음과 같이 정리할 수 있다.

```mermaid
flowchart LR

    FE["Frontend<br/>SHA Artifact"]
    BE["Backend<br/>SHA Image"]
    AI["AI<br/>SHA Image"]
    CL["Cloud<br/>운영 설정"]

    FE --> S3["Production S3"]

    BE --> ECR1["Amazon ECR"]
    ECR1 --> COMPOSE1["Docker Compose"]
    COMPOSE1 --> EC2A["EC2 Backend Container"]

    AI --> ECR2["Amazon ECR"]
    ECR2 --> COMPOSE2["Docker Compose"]
    COMPOSE2 --> EC2B["EC2 AI Container"]

    CL --> EC2C["EC2<br/>Docker Compose / Nginx 설정"]
```

> **현재 배포 경로**
>
> - **Frontend**  
>   → 선택한 Main Commit SHA의 Artifact를 Production S3에 반영한다.
>
> - **Backend**  
>   → 선택한 Main Commit SHA Image를 ECR에서 가져와 Docker Compose를 통해 EC2에 반영한다.
>
> - **AI**  
>   → 선택한 Main Commit SHA Image를 ECR에서 가져와 Docker Compose를 통해 EC2에 반영한다.
>
> - **Cloud**  
>   → 검증된 Docker Compose와 Nginx 설정을 EC2 운영 환경에 반영한다.

---

### 이 배포 작업을 어디에서 실행할까?

앞에서는 Frontend, Backend, AI, Cloud의 배포 산출물이  
각각 어떤 경로로 운영 환경에 반영되는지 정리하였다.

이제 실제 배포 Workflow를  
**어느 Repository에서 실행하고 관리할지 결정한다.**

현재 가능한 방식은 크게 두 가지로 볼 수 있다.

---

#### 1. 모든 배포를 Cloud Repo에서 중앙 관리

Frontend / Backend / AI Repo에서는  
CI를 통해 배포 가능한 산출물까지만 생성하고,

실제 운영 배포는 모두 Cloud Repo에서 수행하는 방식이다.

**장점**
- Production 배포 Workflow와 AWS 권한을 한 곳에 집중 가능
- 여러 구성요소를 하나의 배포 묶음으로 관리하기 쉬움
- 운영 배포 이력을 한 곳에서 확인하기 쉬움

**현재 V1에서의 부담**
- 배포할 때 다른 Repository의 Main Commit SHA를 Cloud Repo에 다시 전달해야 함
- Frontend까지 포함하면 Cloud Repo가 전체 서비스 배포를 조정하는 역할까지 담당하게 됨
- 현재 규모에 비해 중앙 배포 Workflow가 복잡해질 수 있음

<details>
<summary><strong>상세 판단</strong></summary>

현재 팀은 소규모이며, 일반 배포는 새벽 시간대에 진행하고  
긴급 상황에서만 즉시 배포하는 구조이다.

따라서 대규모 서비스처럼 여러 배포를 중앙에서 자동으로 조정하는  
별도의 배포 구조가 반드시 필요한 상황은 아니다.


</details>

---

#### 2. 각 Repository에서 자신의 Application을 직접 배포

Frontend / Backend / AI는  
각자의 Repository에서 자신의 배포 산출물을 운영 환경에 반영한다.

| Repository | 배포 역할 |
|---|---|
| **Frontend Repo** | 선택한 SHA Artifact → Production S3 |
| **Backend Repo** | 선택한 SHA Image → EC2 Backend Container |
| **AI Repo** | 선택한 SHA Image → EC2 AI Container |
| **Cloud Repo** | Docker Compose / Nginx 등 운영 설정 관리 및 반영 |

Backend와 AI는 동일한 EC2와 Docker Compose를 사용하지만,  
각 Repository가 별도의 Docker Compose 파일을 관리하는 것은 아니다.

**Docker Compose와 Nginx 설정의 기준은 Cloud Repo에서 하나만 관리한다.**

Backend / AI의 배포 Workflow는  
EC2에 배치된 공통 Docker Compose를 사용하면서  
**자신의 Image Tag만 선택한 Main Commit SHA로 변경한 뒤 Compose를 실행한다.**

Docker Compose는 기존 실행 상태와 설정을 비교하므로,  
다른 서비스의 설정이 변경되지 않았다면 해당 Container까지 다시 교체할 필요는 없다.

---

#### 현재 V1에서의 판단

현재 프로젝트는 **소규모 팀 + EC2 1대 + Docker Compose 구조**이며,  
일반 배포는 새벽에 진행하고 긴급 상황에서는 빠르게 배포할 수 있어야 한다.

따라서 V1에서는 모든 배포를 Cloud Repo에 중앙화하기보다,  
**각 Application Repo가 자신의 배포를 직접 수행하는 방식이 더 단순하다.**

개발자가 Production EC2에 직접 접근하는 대신,  
GitHub Actions가 필요한 AWS 권한을 사용해 배포하도록 구성한다.

단점은 각 Repository에서 직접 배포하는 구조이므로  
Frontend / Backend / AI / Cloud에는 각각 배포 Workflow가 필요하다.

하지만 현재 레포는 4개정도로 레포의 개수가 많지 않아 충분히 감당이 가능하다고 판단하였다.

> **결정**
>
> - Frontend → **Frontend Repo에서 S3 배포**
> - Backend → **Backend Repo에서 EC2 배포**
> - AI → **AI Repo에서 EC2 배포**
> - Cloud → **Cloud Repo에서 Docker Compose / Nginx 설정 관리 및 반영**
>
> Docker Compose와 Nginx 설정은 **Cloud Repo를 단일 기준으로 유지**하고,  
> Backend / AI는 공통 Compose에서 자신의 Image Tag만 변경하여 배포한다.

---

## 4. 운영 환경 접근 방식

앞선 CI 설계에서 GitHub Actions의 AWS 접근 방식은  
**OIDC + IAM Role을 사용하기로 결정하였다.**

따라서 CD에서도 동일한 인증 구조를 그대로 사용한다.

각 Repository의 GitHub Actions가 배포에 필요한 AWS 권한만 사용하여  
운영 환경에 변경사항을 반영하며, 개발자가 Production EC2에 직접 접근하여 배포하지 않는다.

또한 Backend / AI 배포 시 EC2가 ECR의 Docker Image를 가져와야 하므로,  
**EC2 IAM Role에는 ECR Pull에 필요한 최소 권한을 부여한다.**

현재 팀은 6명의 소규모 팀이므로  
별도의 복잡한 배포 승인 절차를 추가하기보다,  
**배포 시점과 영향 범위는 팀 내 소통을 통해 확인한다.**

Backend / AI / Cloud의 EC2 작업은  
**SSM Run Command를 통해 실행하여 Production EC2에 직접 접근하지 않도록 한다.**

> **결정**
>
> - GitHub Actions → **OIDC + IAM Role**
> - EC2 → **ECR Pull 최소 권한**
> - 개발자의 Production EC2 직접 접근은 최소화
> - 별도의 복잡한 승인 절차 없이 팀 내 소통을 통해 배포를 관리

---

## 5. 배포 성공 확인

앞에서는 각 Repository의 GitHub Actions가  
운영 환경에 변경사항을 반영하는 방식까지 결정하였다.

이제 배포가 실행된 이후  
**어디까지 확인해야 정상적으로 배포되었다고 판단할지 기준을 정한다.**

---

### 배포 성공 확인의 목적

앞선 CI 단계에서는 이미 다음 항목을 검증하였다.

- Test
- Application Build
- Docker Image Build

따라서 CD 이후에 모든 기능을 다시 검증할 필요는 없다.

CD 단계에서 확인해야 하는 핵심은  
**CI에서 검증한 산출물이 실제 운영 환경에서 정상적으로 실행되고, 사용자의 요청을 받을 수 있는 상태인지 확인하는 것**이다.

---

### V1 배포 성공 확인 범위

| 대상 | 확인 기준 |
|---|---|
| **Frontend** | 실제 Production URL에 정상 접근 가능한지 확인 |
| **Backend** | 외부 API Domain을 통한 Health Check 정상 응답 확인 |
| **AI / Embedding** | Health Check 정상 응답 확인 |
| **Cloud** | Backend와 AI의 기존 Health Check를 수행하여 설정 변경 영향 확인 |
| **외부 생성형 AI API** | 배포 성공 조건에서는 제외 |

Backend Health Check를 실제 외부 Domain을 통해 수행하면  
`외부 요청 → Nginx → Backend` 경로가 함께 확인되므로,  
현재 V1에서는 Nginx를 별도의 배포 성공 검증 대상으로 추가하지 않는다.

또한 Backend가 사용하는 외부 생성형 AI API는  
우리 Application의 배포 상태와 별개의 외부 의존성이다.

외부 API의 일시적인 장애로 인해  
정상적으로 배포된 Backend까지 배포 실패로 판단할 수 있으므로,  
**외부 AI API 호출 성공 여부는 CD의 배포 성공 조건에 포함하지 않는다.**

---

### 추가 Smoke Check는 필요한가?

대표 읽기 API를 호출하여  
실제 기능까지 확인하는 Smoke Check를 추가할 수도 있다.

하지만 현재는 CI에서 기능 검증을 수행하고 있으며,  
V1에서는 배포 검증 자체가 빠른 변경과 피드백 반영을 방해하지 않는 것이 중요하다.

따라서 초기에는 별도의 대표 API Smoke Check까지 추가하지 않는다.

운영 과정에서

**Health Check는 정상인데 실제 API 기능이 반복적으로 실패하는 문제**

가 발생하는 경우에만  
대표 읽기 API를 이용한 Smoke Check를 추가한다.

> **결정**
>
> V1에서는 배포 후 **실제 운영 환경에서 정상적으로 응답하는지만 최소 수준으로 확인한다.**
>
> - Frontend → Production URL 확인
> - Backend → 외부 Domain Health Check
> - AI / Embedding → Health Check
> - Cloud → Backend / AI 기존 Health Check 확인
>
> Nginx는 Backend Health Check 과정에서 함께 확인하고,  
> 외부 생성형 AI API와 별도 Smoke Check는 초기 범위에서 제외한다.
>
> **빠른 변경과 피드백 반영을 위해 배포 검증은 필요한 수준까지만 유지한다.**
---

## 6. 배포 실패 처리 및 Rollback

앞에서는 배포 이후 Health Check를 통해  
실제 운영 환경에서 Application이 정상적으로 응답하는지 확인하기로 하였다.

이제 배포 결과가 정상 기준을 만족하지 못했을 때  
**어떻게 이전 정상 상태로 복구할지 결정한다.**

---

### 1. 배포 실패 시 어떻게 처리할까?

배포 이후 Health Check가 실패하면  
새로운 배포 상태를 그대로 유지하지 않는다.

현재 V1은 무중단 배포나 복잡한 자동 복구 구조보다  
**문제가 발생했을 때 빠르게 정상 상태로 복구하는 것**이 더 중요하다.

따라서 배포 실패 시에는  
문제를 바로 수정하여 다시 배포하기보다,

**우선 직전 정상 상태로 Rollback하여 서비스를 정상화한 뒤  
실패 원인을 확인하고 수정한다.**

```mermaid
flowchart LR

    A["배포 실행"]
    B["Health Check"]
    C{"정상?"}
    D["배포 완료"]
    E["직전 정상 상태로 Rollback"]
    F["Rollback 상태 확인"]
    G["실패 원인 수정"]

    A --> B --> C
    C -- Yes --> D
    C -- No --> E
    E --> F --> G
```

> **결정**
>
> 배포 이후 정상 기준을 만족하지 못하면  
> **직전 정상 상태로 우선 Rollback한다.**
>
> 서비스 정상화 이후 실패 원인을 확인하고 수정한 뒤 다시 배포한다.

---

### 2. Rollback 대상은 어떻게 식별할까?

Rollback을 수행하려면  
**어떤 상태가 직전 정상 상태였는지 구분할 수 있어야 한다.**

이를 위해 `v1.0.0`, `v1.0.1`과 같은 별도의 Semantic Version을 관리할 수도 있다.

하지만 현재 서비스는 초기 V1 단계이며,  
사용자 피드백에 따라 기능 변경과 Bug Fix가 반복될 가능성이 높다.

또한 현재 배포는 명확한 Release 단위보다  
필요한 변경사항을 빠르게 운영에 반영하는 방식에 가깝다.

앞선 CI 설계에서도 이미 Frontend / Backend / AI의 배포 산출물을  
**Main Commit SHA 기준으로 생성하고 관리**하고 있다.

따라서 V1에서는 별도의 Version 체계를 추가하기보다  
기존 Main Commit SHA를 그대로 Rollback 식별 기준으로 사용하는 것이 더 단순하다.

| 방식 | 현재 V1에서의 판단 |
|---|---|
| **Semantic Versioning** | Release 단위 관리가 추가로 필요하며 현재 V1에서는 관리 부담이 큼 |
| **Main Commit SHA** | 이미 CI 산출물과 연결되어 있고 별도 Version 관리가 필요 없음 |

> **결정**
>
> V1에서는 별도의 Semantic Versioning을 도입하지 않는다.
>
> **배포와 Rollback 대상은 Main Commit SHA를 기준으로 식별한다.**
>
> 이를 통해 잦은 변경에 대응하면서도  
> 별도의 Version 관리 부담을 추가하지 않는다.

---

### 직전 정상 SHA는 어디에 저장할까?

앞에서는 배포 실패 시  
**직전 정상 상태로 Rollback하고, 배포 및 Rollback 대상을 Main Commit SHA로 식별하기로 하였다.**

따라서 Rollback을 빠르게 수행하려면  
현재 운영 중인 정상 SHA를 별도로 기록해둘 필요가 있다.

현재 고려할 수 있는 방식은 다음과 같다.

| 방식 | 특징 | 현재 판단 |
|---|---|---|
| **EC2 로컬 파일** | 구현은 단순하지만 운영 서버와 상태 정보가 함께 묶임 | 보조 수단으로는 가능 |
| **SSM Parameter Store** | EC2 외부에서 상태값을 관리하고 Workflow에서 직접 조회·갱신 가능 | **적합** |
| **GitHub Actions 실행 기록** | 별도 저장소는 필요 없지만, 직전 정상 SHA를 자동으로 조회하려면 추가 로직이 필요함 | 보조 이력 용도 |
| **Cloud Repo 상태 파일** | Git으로 이력 관리 가능하지만 배포마다 Commit 관리가 필요함 | V1에서는 과함 |

현재 V1은 클라우드 담당자가 1명이고,  
배포 자동화 자체가 새로운 운영 부담이 되지 않는 것이 중요하다.

또한 EC2 장애나 교체와 관계없이 Rollback 기준을 유지하고,  
각 Repository의 GitHub Actions에서 쉽게 조회·갱신할 수 있어야 한다.

그리고 현재 Secret을 parameter Store에서 관리하고 있어 관리 지점을 모을 수 있다.

따라서 현재 정상 SHA는  
**SSM Parameter Store에서 관리하는 방식이 가장 적합하다.**

---

### Parameter Store에는 어떤 값을 저장할까?

별도의 `previous-sha`를 계속 관리하지 않고,  
**현재 운영 중인 마지막 정상 SHA 하나만 저장한다.**

예를 들어 Backend가 현재 정상적으로 `aaa111` SHA로 운영 중이라면 다음과 같다.

각 Repository의 현재 정상 SHA는 다음과 같이 관리한다.

```text
/prod/frontend/current-sha = aaa111
/prod/backend/current-sha  = bbb222
/prod/ai/current-sha       = ccc333
/prod/cloud/current-sha    = ddd444
```

Rollback용 SHA는 민감 정보가 아니므로  
Parameter Store의 **Standard String Parameter**로 관리한다.

---

### 배포할 때는 어떻게 동작할까?

새로운 Backend SHA `ccc333`을 배포한다고 가정한다.

```mermaid
flowchart LR

    A["Parameter Store<br/>current-sha = aaa111"]
    B["Workflow에서<br/>OLD_SHA = aaa111"]
    C["새 SHA ccc333 배포"]
    D["Health Check"]
    E["current-sha = ccc333 갱신"]
    F["aaa111로 Rollback"]

    A --> B --> C --> D
    D -- 성공 --> E
    D -- 실패 --> F
```

배포 Workflow는 다음 순서로 동작한다.

1. Parameter Store에서 현재 정상 SHA 조회
2. 조회한 값을 Workflow 내부의 `OLD_SHA`로 임시 저장
3. 새로운 SHA를 운영 환경에 배포
4. Health Check 수행

#### 배포 성공

Health Check가 성공하면

```text
current-sha = aaa111
```

을

```text
current-sha = ccc333
```

으로 덮어쓴다.

즉, **새로운 SHA가 다음 Rollback의 기준이 되는 현재 정상 SHA**가 된다.


#### 배포 실패

Health Check가 실패하면  
Parameter Store의 `current-sha`는 아직 기존 정상 SHA인 `aaa111`을 유지하고 있다.

따라서 Workflow에서 미리 조회한 `OLD_SHA=aaa111`을 이용하여  
직전 정상 상태로 Rollback한다.

---

> **결정**
>
> V1에서는 현재 운영 중인 정상 SHA를  
> **SSM Parameter Store의 Standard String Parameter로 관리한다.**
>
> Parameter Store에는 Frontend / Backend / AI / Cloud별  
> **현재 정상 SHA 하나만 저장**하고,
> 새 배포가 성공한 경우에만 해당 값을 새로운 SHA로 갱신한다.
>
> 배포에 실패한 경우에는 기존 정상 SHA를 이용하여  
> **직전 정상 상태로 자동 Rollback한다.**

---

## 7. 배포 권한 구성 정리

앞에서는 CD Workflow가 운영 환경에 접근하는 방식과,  
Frontend / Backend / AI / Cloud가 각각 어떤 AWS Resource를 사용하는지 결정하였다.

또한 배포와 Rollback 과정에서  
SSM Run Command, ECR Image Pull, Parameter Store 조회·갱신 등  
여러 AWS 권한이 각각 필요하다는 점도 확인하였다.

따라서 지금까지 결정한 내용을 기준으로  
**각 주체가 실제로 어떤 권한을 가져야 하는지 한 번에 정리한다.**

배포 과정에서는 각 주체가 필요한 AWS Resource에만 접근할 수 있도록  
**최소 권한 원칙**으로 IAM Role을 구성한다.

| 주체 | 필요한 권한 | 사용 목적 |
|---|---|---|
| **Frontend GitHub Actions** | S3 Upload / Sync<br/>Parameter Store Read / Write | Frontend Artifact 배포<br/>현재 정상 Frontend SHA 조회·갱신 |
| **Backend GitHub Actions** | SSM Run Command<br/>Parameter Store Read / Write | EC2에서 Backend 배포 실행<br/>현재 정상 Backend SHA 조회·갱신 |
| **AI GitHub Actions** | SSM Run Command<br/>Parameter Store Read / Write | EC2에서 AI 배포 실행<br/>현재 정상 AI SHA 조회·갱신 |
| **Cloud GitHub Actions** | SSM Run Command<br/>Parameter Store Read / Write | Docker Compose / Nginx 설정을 EC2에 반영<br/>현재 정상 Cloud SHA 조회·갱신 |
| **EC2 IAM Role** | ECR Pull<br/>Parameter Store Read<br/>SSM Managed Instance | Backend / AI Image Pull<br/>Application Secret 조회<br/>SSM을 통한 EC2 관리 |

### 권한 구성 기준

- GitHub Actions는 **OIDC + Repository별 IAM Role**을 사용한다.
- 각 Workflow에는 자신의 배포에 필요한 권한만 부여한다.
- ECR Image Pull과 Application Secret 조회는 **EC2 IAM Role**이 담당한다.
- 개발자 개인에게 Production AWS / EC2 직접 접근 권한을 배포 목적으로 확대하지 않는다.

> **결정**
>
> V1에서는 GitHub Actions와 EC2에  
> **각자의 역할에 필요한 AWS 권한만 최소한으로 부여한다.**
>
> 사람에게 Production 권한을 직접 넓히기보다,  
> **GitHub Actions IAM Role과 EC2 IAM Role을 통해 배포 권한을 분리하여 관리한다.**

---

## 8. 최종 CD Pipeline

지금까지 결정한 배포 대상 선택, 운영 환경 반영 방식,  
AWS 접근 방식, 배포 성공 확인, Rollback, 권한 구성을  
하나의 흐름으로 정리하면 다음과 같다.

```mermaid
flowchart TB

    FECI["Frontend CI 완료<br/>Main Commit SHA Artifact 저장"]
    BECI["Backend CI 완료<br/>SHA Image ECR 저장"]
    AICI["AI CI 완료<br/>SHA Image ECR 저장"]
    CLCI["Cloud CI 완료<br/>Compose / Nginx 설정 검증"]

    FECI --> FESELECT["배포할 Frontend SHA 선택"]
    BECI --> BESELECT["배포할 Backend SHA 선택"]
    AICI --> AISELECT["배포할 AI SHA 선택"]
    CLCI --> CLSELECT["배포할 Cloud SHA 선택"]

    FESELECT --> FECD["Frontend Repo<br/>CD Workflow 실행"]
    BESELECT --> BECD["Backend Repo<br/>CD Workflow 실행"]
    AISELECT --> AICD["AI Repo<br/>CD Workflow 실행"]
    CLSELECT --> CLCD["Cloud Repo<br/>CD Workflow 실행"]

    FECD --> FEAWS["OIDC + IAM Role"]
    BECD --> BEAWS["OIDC + IAM Role"]
    AICD --> AIAWS["OIDC + IAM Role"]
    CLCD --> CLAWS["OIDC + IAM Role"]

    FEAWS --> FEPREV["Parameter Store<br/>현재 정상 SHA 조회"]
    BEAWS --> BEPREV["Parameter Store<br/>현재 정상 SHA 조회"]
    AIAWS --> AIPREV["Parameter Store<br/>현재 정상 SHA 조회"]
    CLAWS --> CLPREV["Parameter Store<br/>현재 정상 SHA 조회"]

    FEPREV --> FEDEPLOY["선택한 Artifact<br/>Production S3 반영"]

    BEPREV --> BESSM["SSM을 통해 EC2 배포 실행"]
    BESSM --> BEDEPLOY["Backend Image Tag 변경<br/>공통 Docker Compose 실행"]

    AIPREV --> AISSM["SSM을 통해 EC2 배포 실행"]
    AISSM --> AIDEPLOY["AI Image Tag 변경<br/>공통 Docker Compose 실행"]

    CLPREV --> CLSSM["SSM을 통해 EC2 설정 반영"]
    CLSSM --> CLDEPLOY["선택한 SHA 시점의<br/>Docker Compose / Nginx 설정 반영"]

    FEDEPLOY --> FECHECK["Production URL 확인"]
    BEDEPLOY --> BECHECK["외부 Domain Health Check"]
    AIDEPLOY --> AICHECK["AI / Embedding Health Check"]
    CLDEPLOY --> CLCHECK["Backend + AI<br/>기존 Health Check 수행"]

    FECHECK --> FEOK{"정상?"}
    BECHECK --> BEOK{"정상?"}
    AICHECK --> AIOK{"정상?"}
    CLCHECK --> CLOK{"정상?"}

    FEOK -- Yes --> FEUPDATE["current-sha 갱신"]
    BEOK -- Yes --> BEUPDATE["current-sha 갱신"]
    AIOK -- Yes --> AIUPDATE["current-sha 갱신"]
    CLOK -- Yes --> CLUPDATE["current-sha 갱신"]

    FEOK -- No --> FEROLLBACK["기존 정상 SHA Artifact로 Rollback"]
    BEOK -- No --> BEROLLBACK["기존 정상 SHA Image로 Rollback"]
    AIOK -- No --> AIROLLBACK["기존 정상 SHA Image로 Rollback"]
    CLOK -- No --> CLROLLBACK["기존 정상 SHA 시점의<br/>설정으로 자동 Rollback"]

    FEUPDATE --> FESUCCESS["배포 완료"]
    BEUPDATE --> BESUCCESS["배포 완료"]
    AIUPDATE --> AISUCCESS["배포 완료"]
    CLUPDATE --> CLSUCCESS["배포 완료"]
```

### Repository별 최종 CD 흐름

| Repository | 배포 대상 | 운영 반영 | 성공 확인 | 실패 시 |
|---|---|---|---|---|
| **Frontend** | Main Commit SHA Artifact | Production S3 | Production URL 확인 | 기존 정상 SHA Artifact 재배포 |
| **Backend** | Main Commit SHA Image | ECR → EC2 Docker Compose | 외부 Domain Health Check | 기존 정상 SHA Image로 Rollback |
| **AI** | Main Commit SHA Image | ECR → EC2 Docker Compose | AI / Embedding Health Check | 기존 정상 SHA Image로 Rollback |
| **Cloud** | Main Commit SHA 기준 설정 | Docker Compose / Nginx → EC2 | Backend + AI 기존 Health Check | 기존 정상 SHA 시점 설정으로 자동 Rollback |
---

### V1 CD 핵심 기준

- **Continuous Delivery** 방식 사용
- 일반 배포는 새벽, 긴급 배포는 필요 시 즉시
- 각 Repository가 자신의 배포를 직접 수행
- 배포 대상은 **Main Commit SHA** 기준으로 선택
- 배포 후 최소 수준의 Health Check 수행
- 성공 시 `current-sha` 갱신
- 실패 시 **각 Repository의 직전 정상 SHA를 기준으로 자동 Rollback**
- 별도의 Semantic Versioning은 사용하지 않음

결과적으로 V1에서는  
**빠른 변경과 피드백 반영을 유지하면서, 특정 담당자에게 배포가 종속되지 않고  
필요한 경우 빠르게 이전 정상 상태로 복구할 수 있는 단순한 구조**로 설계한다.

---

## 현재 CD 설계의 한계

현재 V1의 CD는  
**배포 의존성을 줄이고, 운영 서버 직접 접근을 최소화하면서, 실패 시 빠르게 복구하는 것**을 우선하여 설계하였다.

이를 통해 구조를 단순하게 유지할 수 있지만,  
그만큼 일부 자동화와 안정성은 포기하였다.

---

### 1. 여러 Repository의 배포 조합을 자동으로 보장하지 않는다

Frontend / Backend / AI / Cloud는  
각 Repository에서 독립적으로 배포한다.

따라서 하나의 기능이 여러 Repository에 걸쳐 변경되는 경우,  
어떤 SHA 조합을 함께 배포해야 하는지 시스템이 자동으로 관리하지 않는다.

**얻은 것**
- Repository별 독립 배포
- 단순한 Workflow
- 필요한 구성요소만 빠르게 배포

**한계**
- 여러 Repository 간 배포 순서와 SHA 조합을 팀이 직접 확인해야 함
- 잘못된 조합을 시스템 차원에서 막지는 못함

---

### 3. 무중단 배포를 보장하지 않는다

현재 운영 환경은 **EC2 1대 + Docker Compose**이므로  
Container 교체 과정에서 짧은 서비스 중단이 발생할 수 있다.

**얻은 것**
- 낮은 비용
- 단순한 인프라와 배포 구조
- 운영 부담 감소

**한계**
- 배포 중 서비스 중단 가능
- Blue-Green / Rolling Deployment와 같은 무중단 배포는 지원하지 않음

---

### 3. Health Check만으로 실제 기능 전체를 검증하지 않는다

CD에서는 배포 후 Application이 정상적으로 실행되는지를  
최소 수준의 Health Check로 확인한다.

따라서 Health Check가 성공하더라도  
특정 API나 실제 사용자 기능에서 오류가 발생할 가능성은 남아 있다.

**얻은 것**
- 빠르고 단순한 배포 검증
- CD Workflow 실행 시간 감소

**한계**
- 실제 사용자 흐름 전체를 검증하지 못함
- Health Check에서 발견되지 않는 기능 오류가 운영에서 발생할 수 있음

---

### 4. Application Rollback이 전체 시스템 Rollback을 의미하지 않는다

현재 Rollback은 Main Commit SHA를 기준으로  
Artifact, Docker Image, Cloud 설정을 이전 상태로 되돌린다.

하지만 Database Schema나 실제 데이터까지 변경된 경우에는  
Application만 이전 Version으로 되돌려도 완전히 복구되지 않을 수 있다.

**얻은 것**
- Application 배포 실패 시 빠른 복구
- SHA 기준의 단순한 Rollback

**한계**
- Database Schema / 데이터 변경까지 자동으로 복구하지 않음
- 향후 DB Migration이 많아지면 별도 Rollback 전략이 필요함

---

### 5. 별도의 Staging 환경이 없다

현재는 CI를 통과한 산출물을 Production에 배포한 뒤  
Health Check를 수행한다.

**얻은 것**
- 추가 인프라 비용 없음
- 관리해야 하는 환경 감소

**한계**
- Production과 유사한 환경에서 사전 배포 검증을 하지 못함
- 실제 운영 환경에서만 발생하는 문제가 Production 배포 후 발견될 수 있음

---

> **현재 Trade-off**
>
> V1에서는 **낮은 비용, 단순한 운영 구조, 빠른 배포와 복구**를 얻는 대신  
> **무중단 배포, Cross-Repository 배포 조정, Staging 검증, 강한 기능 검증, 데이터 수준 Rollback**은 초기 범위에서 제외하였다.
>
> 이후 실제 운영에서 이러한 한계가 반복적으로 문제가 되는 경우  
> 필요한 기능부터 단계적으로 추가한다.