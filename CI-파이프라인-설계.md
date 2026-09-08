## 설계 진행 흐름

`01 CI 도입과 설계 기준`
→ `02 CI 자동화 범위 결정`
→ `03 Repository별 CI 검증 범위`
→ `04 개발 및 Main 통합 흐름`
→ `05 CI 실행 및 실패 처리`
→ `06 배포 산출물 관리`
→ `07 CI 실행 환경 및 AWS 접근`
→ `08 최종 CI Pipeline`

현재 V1의 개발 방식과 운영 조건을 기준으로,  
각 단계의 결정을 다음 단계의 판단 근거로 사용하면서 CI 구조를 구체화한다.

## 1. CI 도입과 설계 기준

### 현재 개발·배포 상황 정리

현재 프로젝트는 **초기 V1 단계**이며,  
실제 사용자 피드백에 따라 기능 수정과 재배포가 반복될 가능성이 높다.

#### 팀 구성

| 역할 | 인원 |
|---|---:|
| **풀스택 개발** | 3명 |
| **AI 개발** | 2명 |
| **클라우드 / 인프라** | 1명 |

#### Repository 구조

Repository는 하나의 Monorepo가 아니라 다음과 같이 분리되어 있다.

- Frontend Repo
- Backend Repo
- AI Repo
- Cloud Repo

또한 팀에서는 기능 개발 과정에서  
**Test Code를 작성하는 방향으로 결정한 상태**이다.

---

### CI가 현재 V1에 필요한가?

현재 팀은 소규모이기 때문에 개발자끼리 직접 소통하면서  
Build와 Test를 수행하는 방식으로도 협업할 수 있다.

따라서 단순히 개발자가 여러 명이라는 이유만으로  
CI가 반드시 필요한 상황은 아니다.

또한 CI를 도입하면 Workflow 작성과 유지 등  
추가적인 관리 작업도 발생한다.

#### 현재 V1에서 반복되는 검증

현재 프로젝트는 완성된 서비스를 안정적으로 운영하는 단계가 아니라,  
실제 사용자에게 V1을 제공하고 피드백을 반영하며 서비스 방향을 검증하는 단계이다.

**V1 개발 흐름**

`사용자 검증 → 피드백 → 기능 수정 → 검증 → 재배포`

사용자 피드백에 따라 코드 변경이 반복되면  
Build와 Test 역시 계속 다시 수행해야 한다.

특히 각 개발자가 자신의 Branch에서 검증을 완료했더라도,  
여러 개발자의 변경사항이 Main에 통합되면  
**통합된 코드 기준으로 다시 Build와 Test를 수행할 필요가 있다.**

또한 현재 팀은 Test Code를 작성하기로 결정하였기 때문에,  
코드가 변경될 때마다 작성된 Test 역시 반복적으로 실행되어야 한다.

| 현재 상황 | 의미 |
|---|---|
| **소규모 팀** | 개발자 간 직접 소통과 수동 검증도 가능 |
| **코드 변경 반복** | 변경될 때마다 Build / Test 재수행 필요 |
| **Main 통합** | 통합된 코드 기준으로 다시 검증 필요 |
| **Test Code 작성** | 코드 변경 시 Test 반복 실행 필요 |
| **CI 도입** | Workflow 작성과 유지 관리 필요 |

결국 CI가 없다면 이러한 검증 과정을  
**개발자가 직접 반복해서 수행해야 한다.**

#### CI 도입 판단

위 상황을 기준으로 CI 도입 여부를 정리하면 다음과 같다.

| 판단 기준 | 현재 상황 |
|---|---|
| **팀 규모** | 소규모이므로 개발자 간 직접 소통과 수동 검증도 가능 |
| **서비스 단계** | 실제 사용자 반응을 확인하는 V1 검증 단계 |
| **변경 가능성** | 사용자 피드백에 따라 코드 수정이 반복될 가능성이 높음 |
| **Test Code** | 팀에서 작성하기로 결정되어 반복 실행 필요 |
| **통합 검증** | Main Branch에 변경사항이 합쳐지면 다시 검증 필요 |
| **CI 운영 부담** | Workflow 구성과 유지 관리 필요 |

CI를 사용하면 코드 변경과 통합이 발생할 때마다  
팀에서 정한 Build와 Test를 동일한 방식으로 자동 실행할 수 있다.

즉, CI는 새로운 검증 기준을 만드는 것이 아니라  
**팀에서 이미 정한 검증 과정을 반복적으로 자동 실행하는 역할**을 한다.

> **결정**
>
> V1에서는 **CI를 도입한다.**
>
> CI가 필요한 이유는 팀 규모가 크기 때문이 아니라,  
> **반복되는 코드 변경과 통합 과정에서 Build와 Test를 자동으로 동일하게 수행하기 위해서이다.**
>
> 다만 CI 과정 자체가 지나치게 길거나 복잡해지면  
> 실행 시간과 관리 부담이 증가하여 V1의 빠른 피드백 반영을 방해할 수 있다.
>
> 따라서 **필요한 검증을 중심으로 CI를 구성하고,  
> 모든 검증을 처음부터 무조건 자동화하지는 않는다.**

---

### CI 도구 선택

앞에서 현재 V1에서는 반복되는 Build와 Test를 자동화하기 위해  
**CI를 도입하기로 결정하였다.**

이제 이를 실제로 실행할 CI 도구를 선택한다.

현재 Repository가 GitHub에 있기 때문에,  
GitHub와 직접 연동할 수 있는 방식과  
별도의 CI Server를 운영하는 방식을 비교하였다.

#### CI 도구 비교

| 도구 | 특징 | 현재 판단 |
|---|---|---|
| **GitHub Actions** | GitHub Repository와 바로 연동 가능하며 별도 CI Server가 필요 없음 | **적합** |
| **Jenkins 등 별도 CI Server** | 직접 설치·운영하고 Server 상태도 관리해야 함 | 현재 V1에서는 추가 운영 부담 |

현재 V1에서는 CI 자체를 위한 별도 Server를 추가로 운영하는 것보다  
기존 GitHub Repository에서 바로 Pipeline을 구성할 수 있는 방식이 더 단순하다고 판단하였다.

또한 현재 클라우드 담당자는 GitHub Actions만 사용해보았기 때문에,  
Jenkins를 사용할 경우 학습에 대한 비용도 무시할 수 없었다.

> **결정**
>
> V1의 CI 도구는 **GitHub Actions**를 사용한다.

---

### V1 CI 설계 방향

CI 도입과 도구 선택까지 결정하였으므로,  
이제 세부 Pipeline을 설계하기 전에 현재 서비스 단계와 팀 상황을 기준으로  
**V1 CI가 만족해야 할 요구사항과 자동화 범위를 먼저 정의한다.**

#### V1 CI 요구사항

| 현재 상황 | CI에 필요한 요구사항 |
|---|---|
| **V1 검증 단계** | 사용자 피드백에 따른 코드 변경과 재검증을 빠르게 반복할 수 있어야 함 |
| **Test Code 작성** | 코드 변경 시 작성한 Test를 반복적으로 자동 실행할 수 있어야 함 |
| **Repository 분리** | 각 Repository의 변경을 독립적으로 검증할 수 있어야 함 |
| **반복되는 Build / Test** | 사람이 매번 동일한 검증을 직접 수행하지 않아도 되어야 함 |
| **빠른 피드백 반영** | CI 자체의 실행과 관리 부담이 개발 속도를 방해하지 않아야 함 |

> **V1 CI 설계 기준**
>
> 반복되는 검증 작업은 자동화하되,  
> **CI 자체가 V1의 빠른 변경과 피드백 반영을 방해할 정도로 복잡해지지 않도록 한다.**

## 2. CI 자동화 범위 결정

앞에서는 현재 V1에서 CI를 도입하고,
GitHub Actions를 사용하기로 결정하였다.

또한 반복되는 검증은 자동화하되,
**CI 자체가 V1의 빠른 변경과 피드백 반영을 방해할 정도로 복잡해지지 않도록 한다**는 설계 기준을 정하였다.

이제 이 기준에 따라
**CI에서 어디까지 자동화할 것인지 결정한다.**

---

### 전체 CI 자동화 범위

현재 Frontend, Backend, AI는 서로 다른 Repository에서 개발되지만,
실제 서비스에서는 각 Repository의 결과물이 서로 연결되어 함께 동작한다.

따라서 각 Repository가 개별적으로 정상인지 확인하는 것뿐 아니라,

**서로 다른 Repository의 Version을 함께 조합했을 때도 정상적으로 동작하는지
CI에서 검증할 필요가 있는지 판단해야 한다.**

이를 기준으로 검증 범위를 두 가지 방향으로 나누어 판단하였다.

#### 방향 1. Repository 내부 검증

현재 Frontend, Backend, AI는 서로 다른 Repository에서 개발되고 있으며,
각 Repository에서는 코드 변경에 따른 Build와 Test가 반복적으로 발생한다.

따라서 **Repository 내부의 반복 검증은 자동화 효과가 명확하다.**

#### 방향 2. 전체 통합 검증

반면 여러 Repository의 특정 Version을 매번 하나의 환경에 조합하여
전체 서비스 흐름까지 자동으로 검증하려면 다음과 같은 추가 관리가 필요하다.

- 여러 Repository의 Version 조합
- 전체 서비스를 실행할 통합 환경
- 기능 변경에 따른 Test Scenario 수정

현재 V1에서는 사용자 피드백에 따라
기능과 서비스 흐름 자체가 변경될 가능성이 높다.

따라서 전체 서비스 통합 검증까지 처음부터 CI에 포함하면,
통합 Test를 유지하기 위한 작업이 증가하여
앞에서 정의한 **빠른 피드백 반영**이라는 요구사항과 맞지 않는다.

또한 현재 팀은 풀스택 3명, AI 2명 규모이므로
Frontend, Backend, AI 간 변경사항을 직접 공유하고
필요한 연동을 개발 과정에서 함께 확인하는 것도 가능한 수준이다.

현재 서비스 역시 많은 독립 서비스가 복잡하게 연결된 구조는 아니기 때문에,
초기 V1에서는 직접적인 협업과 수동 연동 확인으로도 대응할 수 있다고 판단하였다.

> **초기 V1 CI 자동화 방향**
>
> **각 Repository에서 반복적으로 발생하는 검증을 우선 자동화한다.**
>
> 여러 Repository를 매번 조합하여
> 전체 서비스 흐름을 검증하는 자동화는 초기 CI 범위에서는 제외한다.

---


### Repository 내부 검증 범위

앞에서는 초기 V1에서
**각 Repository 내부의 반복 검증을 우선 자동화하기로 결정하였다.**

이에 따라 Repository 내부에서는 다음과 같은 기본 검증을 수행한다.

`Test → Build / 실행 가능 여부 확인`

- **Test**: 작성한 Test Code가 정상적으로 통과하는지 확인
- **Build / 실행 가능 여부 확인**: Application이 정상적으로 Build되거나 실행 가능한지 확인

> **기본 검증 범위**
>
> 초기 V1에서는 각 Repository 내부에서
> **정적 검사 → Test → Build / 실행 가능 여부 확인**을 기본 검증 범위로 사용한다.

---
### 전체 구조

초기 V1의 CI는 각 Repository의 변경사항을
**독립적으로 검증하는 구조**로 시작한다.

```mermaid
flowchart LR

    FE[Frontend Repo]
    BE[Backend Repo]
    AI[AI Repo]

    FE --> FECI[Frontend CI]
    BE --> BECI[Backend CI]
    AI --> AICI[AI CI]

    FECI --> FEV[Frontend 검증 완료]
    BECI --> BEV[Backend 검증 완료]
    AICI --> AIV[AI 검증 완료]

    CR[Cloud Repo<br/>Docker Compose / Nginx 설정]

    FEV -. 이후 배포 단계에서 사용 .-> CR
    BEV -. 이후 배포 단계에서 사용 .-> CR
    AIV -. 이후 배포 단계에서 사용 .-> CR

    CR --> DEPLOY[배포 단계]
```

---
## 3. Repository별 CI 검증 범위

앞에서 Repository 내부에서 수행할  
**기본 검증 범위를 결정하였다.**

다만 Frontend, Backend, AI, Cloud는  
역할과 배포 방식이 서로 다르기 때문에  
모든 Repository에 동일한 검증 과정을 적용하지는 않는다.

이제 각 Repository의 특성을 기준으로  
**실제로 어떤 검증을 수행할지 구체화한다.**

---

### Frontend Repo CI

Frontend는 **React CSR 기반**이며,  
Build 과정에서 생성된 정적 파일을 S3에서 제공한다.

| 검증 항목 | 확인 목적 |
|---|---|
| **Test** | Frontend 내부의 Unit Test와 필요한 Integration Test가 정상적으로 통과하는지 확인 |
| **Application Build** | 실제 S3에 배포할 정적 파일이 정상적으로 생성되는지 확인 |

<details>
<summary><strong>Frontend CI 판단 근거</strong></summary>

Frontend는 서버에서 화면을 동적으로 렌더링하는 구조가 아니라  
Build 과정에서 생성된 정적 파일을 S3에서 제공한다.

따라서 코드 변경 이후에는  
Frontend 내부의 기능 검증과 실제 정적 결과물 생성 여부를 반복적으로 확인해야 한다.

여기서 Test는 전체 서비스를 실제 사용자 흐름으로 검증하는 E2E Test가 아니라,  
**Frontend Repository 내부의 Unit Test와 필요한 Integration Test를 의미한다.**

</details>

> **Frontend CI 검증 범위**
>
> `Test → Application Build`

---

### Backend Repo CI

Backend는 Spring 기반 Application이며,  
최종적으로 Docker Image 형태로 배포된다.

| 검증 항목 | 확인 목적 |
|---|---|
| **Test** | 작성한 Test Code가 변경 이후에도 정상적으로 통과하는지 확인 |
| **Application Build** | Spring Application이 정상적으로 Build되는지 확인 |
| **Docker Image Build** | 실제 배포에 사용할 Docker Image가 정상적으로 생성되는지 확인 |

<details>
<summary><strong>Backend CI 판단 근거</strong></summary>

Frontend와 달리 Backend는  
Application Build 결과가 그대로 배포되는 것이 아니라  
Docker Image로 다시 만들어져 EC2에서 실행된다.

따라서 Application Build만 성공하더라도  
Dockerfile이나 Image 구성에 문제가 있으면 실제 배포 단계에서 실패할 수 있다.

</details>

> **Backend CI 검증 범위**
>
> `Test → Application Build → Docker Image Build`

### AI Repo CI

현재 생성형 AI는 외부 API를 사용하고,  
자체 서버에서는 **Embedding Model만 Container로 실행**한다.

| 검증 항목 | 확인 목적 |
|---|---|
| **Test** | 작성한 Test Code가 변경 이후에도 정상적으로 통과하는지 확인 |
| **Docker Image Build** | 실제 EC2에서 실행할 Embedding Model Image가 정상적으로 생성되는지 확인 |

<details>
<summary><strong>AI CI 판단 근거</strong></summary>

Embedding Model은 Python Library와 모델 파일 등의 실행 환경에 영향을 받기 때문에,  
코드 변경 이후 Test를 통해 기능이 정상적으로 동작하는지 확인할 필요가 있다.

또한 실제 운영에서는 Docker Container로 실행되므로,

Dockerfile이나 Library 구성에 문제가 있으면  
로컬 Test가 정상이어도 배포 단계에서 문제가 발생할 수 있다.

따라서 실제 배포에 사용할 Docker Image가 정상적으로 생성되는지까지 CI에서 확인한다.

</details>

> **AI Repo CI 검증 범위**
>
> `Test → Docker Image Build`
---

### Cloud Repo CI

Cloud Repo에서는 Application 코드를 직접 관리하거나 Build하는 것이 아니라,  
**여러 Container를 실제 운영 환경에서 함께 실행하기 위한 구성을 관리한다.**

| 검증 항목 | 확인 목적 |
|---|---|
| **Docker Compose 설정 검증** | 여러 Container를 실행하기 위한 Compose 설정에 오류가 없는지 확인 |
| **Nginx 설정 검증** | Reverse Proxy와 Routing 설정에 문법 오류가 없는지 확인 |

<details>
<summary><strong>Cloud CI 판단 근거</strong></summary>

앞의 인프라 설계에서는

Nginx, Backend, Embedding Model, MySQL, ChromaDB를  
하나의 EC2에서 Docker Compose로 함께 운영하기로 결정하였다.

이 중 Backend와 Embedding Model은 각 Repository에서 직접 Docker Image를 만들고,

MySQL, ChromaDB, Nginx는 공식 Image를 사용하는 방향으로 정리하였다.

현재 Cloud Repo에서 관리할 주요 항목은 다음과 같다.

- `docker-compose.yml`
- Nginx 설정 파일

Docker Compose에서는 Backend와 Embedding Model의 Image와  
MySQL, ChromaDB, Nginx의 공식 Image를 하나의 실행 구성으로 조합한다.

다만 이는 여러 Application을 함께 실행하여  
E2E Test를 수행한다는 의미는 아니다.

앞에서 V1의 CI는

**반복되는 검증을 자동화하되, CI 자체의 실행과 관리 부담이 빠른 피드백 반영을 방해하지 않아야 한다**는 기준을 정하였다.

Cloud Repo는 Application Repo에 비해 변경 빈도는 낮을 수 있지만,

Docker Compose나 Nginx 설정의 작은 오류도  
Container 실행 실패나 요청 Routing 실패처럼 실제 배포 문제로 바로 이어질 수 있다.

반면 `docker compose config`, Nginx 설정 검증은  
Application Build나 전체 통합 Test에 비해 비교적 가볍게 수행할 수 있다.

따라서 현재 V1에서는

**적은 검증 비용으로 배포 실패 가능성을 줄일 수 있는 기본적인 운영 설정 검증을 CI에 포함한다.**

</details>

> **Cloud Repo CI 검증 범위**
>
> `Docker Compose 설정 검증 → Nginx 설정 검증`
>
> 전체 서비스를 함께 실행하는 E2E Test까지는 수행하지 않고,  
> **현재 V1에서 비용 대비 효과가 높은 기본 설정 검증만 자동화한다.**

### Repository별 CI 검증 범위 정리

- Frontend: `Test → Application Build`
- Backend: `Test → Application Build → Docker Image Build`
- AI: `Test → Docker Image Build`
- Cloud: `Docker Compose 설정 검증 → Nginx 설정 검증`

각 Repository에서는 내부 검증까지만 자동화하며,
여러 Repository를 조합하는 Cross-Repository Integration Test와 E2E Test는
초기 V1 CI 범위에서 제외한다.

---

> **다음 설계 단계**
>
> **이 검증을 어떤 개발 흐름에서 실행할까?**
>
> 지금까지는 CI의 자동화 범위와 Repository별 검증 항목을 결정하였다.
>
> 이제부터는 이러한 검증을 실제 개발 과정에 적용하기 위해
> **Branch 전략과 Main Branch 통합 방식을 결정한다.**

---

## 4. 개발 및 Main 통합 흐름

앞에서는 각 Repository에서  
**CI가 무엇을 검증할 것인지** 결정하였다.

이제 이러한 검증을 실제 개발 흐름에 적용하기 위해  
현재 V1에 적합한 Branch 전략과 Main Branch 통합 기준을 정한다.

---

### V1 Branch 전략

현재 팀은 풀스택 3명, AI 2명, 클라우드 1명의 소규모 팀이며,  
V1에서는 사용자 피드백에 따라 기능을 빠르게 수정하고 다시 검증하는 것이 중요하다.

따라서 `develop`, `release`와 같은 중간 Branch를 추가하기보다  
**작업 Branch에서 개발한 변경사항을 Pull Request를 통해 Main Branch에 통합하는 단순한 구조**를 사용한다.

| Branch | 역할 |
|---|---|
| **`main`** | 각 Repository에서 검증된 변경사항이 최종적으로 통합되는 기준 Branch |
| **`feature/*`** | 새로운 기능을 개발할 때 사용하는 작업 Branch |
| **`fix/*`** | 기존 기능의 오류나 문제를 수정할 때 사용하는 작업 Branch |

#### Branch 이름 규칙

Branch 이름만 보더라도 어떤 작업인지 쉽게 파악할 수 있도록  
**작업 종류와 기능을 함께 나타내는 방식**으로 작성한다.

```text
feature/{기능명}
fix/{수정내용}
```

Branch 이름은 지나치게 세분화하기보다  
**현재 작업 내용을 팀원이 바로 이해할 수 있을 정도로 간단하게 작성한다.**

#### Feature Branch 운영 방식

V1에서는 Feature Branch를 장기간 유지하지 않는다.

하나의 Branch에 여러 기능을 한꺼번에 개발하기보다  
**작은 작업 단위로 Branch를 생성하고, 작업이 완료되면 빠르게 Pull Request를 생성하여 Main에 통합한다.**

Feature Branch가 오래 유지될수록  
다른 개발자의 변경사항과 차이가 커지고,  
Main 통합 시 Conflict나 추가 검증이 증가할 수 있기 때문이다.

> **V1 Branch 전략**
>
> `feature/* 또는 fix/* → Pull Request → main`
>
> 별도의 `develop` 또는 `release` Branch는 두지 않는다.
>
> Feature Branch는 가능한 짧게 유지하고,  
> **작은 변경 단위로 빠르게 Main에 통합한다.**

---

### Main Branch 통합 규칙

앞에서  
`feature/* 또는 fix/* → Pull Request → main`  
구조의 Branch 전략을 사용하기로 결정하였다.

중간 Branch를 두지 않는 대신,  
Main Branch에 변경사항이 들어오는 과정에는 최소한의 통제 기준이 필요하다.

따라서 Main Branch에는 직접 Push하지 않고,  
모든 변경사항은 Pull Request를 통해 통합하며  
**CI 검증 통과를 기본적인 Merge 조건으로 사용한다.**

또한 PR의 CI가 통과한 이후 다른 변경사항이 Main에 먼저 Merge될 수 있으므로,  
**최신 Main 상태를 반영한 기준에서 CI를 통과한 경우에만 Merge한다.**

리뷰 승인은 모든 변경에 필수로 강제하지 않고,  
영향도가 큰 변경이나 추가 확인이 필요한 경우에 선택적으로 진행한다.

<details>
<summary><strong>Code Review 기준</strong></summary>

리뷰는 모든 Pull Request에 필수로 강제하지 않는다.

- **영향 범위가 작고 CI로 충분히 검증 가능한 변경**  
  → 리뷰 없이 Merge 가능

- **서비스 구조나 다른 기능에 영향이 큰 변경**  
  → 관련 팀원의 리뷰 후 Merge

예를 들어 다음과 같은 변경은 리뷰를 우선한다.

- API 구조 변경
- Database Schema 변경
- 인증 / 권한 관련 변경
- 여러 Repository에 영향을 주는 변경
- Docker Compose, Nginx 등 운영 설정 변경
- 큰 범위의 Refactoring

</details>

> **Main Branch 통합 규칙**
>
> - Main Branch 직접 Push 금지
> - 모든 변경은 Pull Request를 통해 Merge
> - CI 검증 통과 후 Merge
> - 리뷰 승인은 필수로 강제하지 않음
> - 영향도가 큰 변경은 관련 팀원의 리뷰 후 Merge

---

> **다음 설계 단계**
>
> **이 개발 흐름에서 CI는 언제 실행할까?**
>
> 지금까지는 작업 Branch 구조와  
> Main Branch에 변경사항을 통합하는 기준을 결정하였다.
>
> 이제부터는 이 흐름 안에서  
> **CI를 어느 시점에 실행할 것인지 결정한다.**

---

## 5. CI 실행 및 실패 처리

앞에서는 작업 Branch 구조와  
Main Branch에 변경사항을 통합하는 기준을 결정하였다.

이제부터는 이 개발 흐름 안에서  
**CI를 어느 시점에 실행하고, 실패했을 때 어떻게 처리할 것인지 결정한다.**

---

### CI 실행 시점 결정

현재 Branch 전략은 다음과 같다.

`feature/* 또는 fix/* → Pull Request → main`

이 흐름 안에서 CI를 실행할 수 있는 시점은 크게 세 가지이다.

#### 1. 작업 Branch에 Push할 때

개발자가 `feature/*` 또는 `fix/*` Branch에 코드를 Push할 때마다  
CI를 실행하는 방식이다.

개발 도중에도 빠르게 문제를 확인할 수 있지만,  
작은 수정이나 중간 작업마다 동일한 CI가 반복 실행될 수 있다.

현재 V1에서는 기능 수정이 자주 발생할 수 있으므로,  
모든 Push마다 전체 검증을 실행하면 불필요한 실행이 많아질 수 있다.

#### 2. Pull Request가 생성되거나 변경될 때

작업이 어느 정도 완료되어  
`main`에 통합하기 위한 Pull Request를 생성하거나 수정했을 때 CI를 실행하는 방식이다.

현재 모든 변경사항은 Pull Request를 통해 Main에 통합되므로,  
**Merge 전에 Repository별 검증을 수행하기에 가장 적절한 시점**이다.

#### 3. Main Branch에 Merge된 이후

Pull Request가 Merge된 이후  
최종 Main 상태에서 다시 CI를 실행하는 방식이다.

최종 Main 상태를 다시 확인할 수 있다는 장점이 있지만,  
PR 단계에서 최신 Main 기준으로 이미 검증했다면 동일한 검증을 다시 수행하게 된다.

#### V1에서의 판단

현재 V1에서는 **Pull Request를 CI의 기본 실행 시점으로 사용한다.**

작업 Branch의 모든 Push마다 전체 검증을 반복하기보다,  
Main에 통합하려는 시점에서 Repository별로 정의한 검증을 자동 실행한다.

또한 앞에서 정한 Main Branch 통합 규칙에 따라  
**최신 Main 상태를 반영한 기준에서 CI를 통과한 변경사항만 Merge한다.**

따라서 Main Merge 이후에는 동일한 검증을 다시 실행하지 않는다.

> **결정**
>
> 현재 V1에서는 **Pull Request를 CI의 기본 실행 시점으로 사용한다.**
>
> 모든 작업 Branch Push마다 동일한 CI를 반복 실행하지 않고,  
> **Main Branch에 변경사항을 통합하기 전에 필요한 검증을 수행한다.**

---

### CI 실패 처리 정책

Pull Request 단계에서 CI를 실행하기로 결정했으므로,  
이제 검증에 실패했을 때 어떻게 처리할 것인지 기준을 정한다.

#### 실패 판단 기준

각 Repository에서 정의한 CI 검증 항목 중  
하나라도 실패하면 해당 CI는 실패로 판단한다.

예시는 다음과 같다.

- Test 실패
- Application Build 실패
- Docker Image Build 실패
- Docker Compose / Nginx 설정 검증 실패

#### 실패 시 처리

CI가 실패한 경우에는  
**Main Branch로 Merge하지 않는다.**

개발자가 실패 원인을 확인하고 수정한 뒤  
해당 PR에 다시 Push하면 CI를 다시 실행한다.

> **CI 실패 처리 기준**
>
> `CI 실패`
> → `Main Merge 중단`
> → `원인 확인 및 수정`
> → `PR 변경`
> → `CI 재실행`
> → `검증 통과 후 Merge`

#### 실패 알림

현재 V1에서는 Pull Request를 중심으로 CI를 사용하고 있으며,  
팀 규모 역시 크지 않다.

따라서 별도의 Slack, SNS 등의 알림 시스템을 추가하기보다  
**GitHub Pull Request와 GitHub Actions에서 제공하는 실패 상태와 알림을 기본으로 사용한다.**

추후 CI 실패를 놓치거나 대응이 늦어지는 문제가 반복될 경우  
별도의 알림 채널을 추가하는 방향으로 확장한다.

---

> **다음 설계 단계**
>
> **검증을 통과한 코드는 실제 배포 산출물로 어떻게 관리할까?**
>
> 지금까지는 CI의 실행 시점과 실패 처리 기준을 결정하였다.
>
> 이제부터는 Main에 통합된 코드를 기준으로  
> **Docker Image와 Frontend Build 결과물을 어떻게 생성하고 관리할지 결정한다.**

## 6. 배포 산출물 관리

앞에서는 CI의 실행 시점과 실패 처리 기준을 결정하였다.

이제부터는 Main에 통합된 코드를 기준으로  
**Docker Image와 Frontend Build 결과물을 어떻게 생성하고 관리할지 결정한다.**

---

### Docker Image 관리 기준

앞의 인프라 설계에서는  
Backend와 Embedding Model을 Docker Container로 실행하기로 하였으며,

직접 Build한 Docker Image는  
**Amazon ECR에 저장하여 관리**하기로 하였다.

또한 Image Version은 `latest`와 같이 변경 가능한 Tag만 사용하는 것이 아니라,

**Git Commit SHA를 Tag로 사용하여 어떤 코드에서 생성된 Image인지 추적할 수 있도록 계획하였다.**

추가로 운영 중 특정 시점을 안정적인 기준점이나 Rollback 지점으로 판단한 경우에는,

**동일한 Image에 `v1.0.0`과 같은 Version Tag를 추가하여 관리한다.**

이를 통해 Image와 Source Code Version을 연결하고,  
이후 동일한 Image를 다시 사용할 수 있도록 한다.

> **기존 인프라 설계 기준**
>
> - Backend / Embedding Model은 직접 Docker Image Build
> - Docker Image는 Amazon ECR에 저장
> - Image Version은 Git Commit SHA 기준으로 관리
> - 안정적인 기준점에는 `v1.0.0`과 같은 Version Tag 추가
> - Image Build와 실제 Production 배포는 분리

이제 이 기준을 바탕으로  
**PR에서 검증한 Image를 어떻게 처리하고, 실제 ECR에 저장할 Image를 어느 시점에 생성할지 결정한다.**

---

### Docker Image 생성 및 저장 시점

Pull Request 단계에서는  
Docker Image가 정상적으로 Build되는지만 검증한다.

실제로 보관하여 이후 사용할 Image는

**Main Branch에 Merge된 최종 Commit을 기준으로 다시 Build하고,  
해당 Commit SHA를 Tag로 적용하여 ECR에 Push한다.**

이렇게 하면 PR 단계의 검증용 Image와  
실제 운영에 사용할 Image의 역할을 구분할 수 있다.

또한 ECR에 저장된 Image가  
어떤 Main Commit에서 생성되었는지도 명확하게 추적할 수 있다.

> **Docker Image 생성 및 저장 기준**
>
> `Pull Request`
>
> → Docker Image Build 가능 여부 검증  
> → `Main Merge`  
> → 최종 Main Commit 기준 Image Build  
> → Commit SHA Tag 적용  
> → Amazon ECR Push

---

### Frontend Build 결과물 관리 기준

Frontend는 React CSR 기반으로,

Docker Image가 아니라  
**Application Build를 통해 생성된 정적 파일을 S3에서 제공**한다.

따라서 Backend와 Embedding Model처럼  
Docker Image를 생성하여 ECR에 저장하는 과정은 필요하지 않는다.

현재 CI에서는 Pull Request 단계에서  
Frontend Test와 Application Build가 정상적으로 수행되는지만 검증한다.

실제 S3에 저장할 정적 결과물은  
**Main Branch에 Merge된 최종 코드를 기준으로 Build하여 Github Actions Artifact에 저장하여 사용한다.**

> **Frontend Build 결과물 관리 기준**
>
> `Pull Request`
>
> → Test / Application Build 검증  
> → `Main Merge`  
> → 최종 Main 기준 Application Build  
> → Main Commit SHA 기준 GitHub Actions Artifact 저장   
> → Production S3 반영은 이후 CD 단계에서 결정한다.

---

### ECR Image Lifecycle 기준

현재 V1은 사용자 피드백에 따른 기능 수정과 Bug Fix가 반복되고,  
여러 개발자가 동시에 작업하므로 Main Merge가 자주 발생할 가능성이 높다.

초기에는 하루 **1~3회 정도의 Main Merge**가 발생할 수 있다고 가정한다.

주 5일 기준으로 보면 약 **주 5~15회의 변경**이 발생할 수 있으므로,  
최근 **30개의 Commit SHA Image를 보관**한다.

이를 통해 변경 빈도에 따라 약 **2~6주 정도의 최근 Image 이력**을 유지하면서,  
필요한 경우 이전 Version으로 Rollback할 수 있도록 한다.

| Image 유형 | 보관 기준 |
|---|---|
| **Commit SHA Tag Image** | 최근 **30개** 보관 |
| **Untagged Image** | 생성 후 **7일**이 지나면 자동 삭제 |
| **Version Tag Image (`v1.0.0` 등)** | 안정적인 Rollback 기준으로 별도 보관 |

> **결정**
>
> 초기 V1에서는 하루 1~3회 정도의 Main Merge를 기준으로  
> **최근 SHA Image 30개를 유지한다.**
>
> Tag가 없는 Untagged Image는 7일 후 자동 삭제하고,  
> `v1.0.0`과 같은 안정적인 기준점 Image는 자동 삭제 대상에서 제외한다.

---

> **다음 설계 단계**
>
> **CI Workflow는 어떤 환경에서 실행하고, AWS에는 어떻게 접근할까?**
>
> 지금까지는 Main에 통합된 코드를 기준으로  
> **Docker Image와 Frontend Build 결과물의 생성·저장·보관 기준을 결정하였다.**
>
> 이제부터는 GitHub Actions Workflow를 실행할 Runner와  
> **AWS 접근 방식 및 ECR 권한 기준을 결정한다.**

## 7. CI 실행 환경 및 AWS 접근

앞에서는 Main에 통합된 코드를 기준으로  
Docker Image와 Frontend Build 결과물의 생성·저장·보관 기준을 결정하였다.

이제 실제 CI Workflow를  
**어떤 환경에서 실행하고, AWS에는 어떤 방식으로 접근할지 결정한다.**

---

### GitHub Actions Runner 방식

앞에서는 CI 도구로 GitHub Actions를 사용하고,  
PR을 기준으로 Repository별 검증을 자동 실행하기로 하였다.

이제 이러한 Workflow를  
**어떤 Runner에서 실행할 것인지** 결정한다.

GitHub Actions Runner는 크게  
GitHub에서 제공하는 **GitHub-hosted Runner**와  
직접 운영하는 **Self-hosted Runner**로 나눌 수 있다.

| 방식 | 특징 | 현재 판단 |
|---|---|---|
| **GitHub-hosted Runner** | 별도 Server 운영 없이 GitHub에서 제공하는 실행 환경 사용 | **적합** |
| **Self-hosted Runner** | 직접 Server를 구성하고 Runner 상태와 실행 환경을 관리해야 함 | 현재 V1에서는 추가 운영 부담 |

현재 팀은 클라우드 담당자가 1명이며,  
V1에서는 사용자 피드백에 따른 기능 변경과 검증을 빠르게 반복하는 것이 중요하다.

Self-hosted Runner를 사용하면  
Runner Server의 설치, 업데이트, 장애 대응, 실행 환경 관리까지 추가로 담당해야 한다.

반면 현재 CI는 Test, Application Build, Docker Image Build 등  
일반적인 검증 작업이 중심이므로,  
별도의 전용 실행 환경이 반드시 필요한 상황은 아니다.

> **결정**
>
> V1 CI는 **GitHub-hosted Runner**를 사용한다.
>
> 별도의 Self-hosted Runner 운영은 현재 범위에서 제외하고,  
> 추후 전용 실행 환경이나 특수한 자원이 필요한 경우 다시 검토한다.

---

### AWS 접근 및 ECR 권한 기준

GitHub Actions가 ECR에 Image를 Push하려면 AWS 인증이 필요하다.

장기 Access Key를 사용하면  
Key 노출, 교체, 폐기·재발급 등의 관리가 필요하고,  
외부에 장기간 자격증명을 저장해야 하는 보안 부담도 발생한다.

따라서 현재 V1에서는  
**장기 Access Key를 저장하지 않고, OIDC + IAM Role을 통해  
GitHub Actions 실행 시 필요한 임시 권한만 부여하는 방식**을 사용한다.

| 주체 | 권한 |
|---|---|
| **GitHub Actions** | ECR Push |
| **EC2** | ECR Pull |

> **결정**
>
> GitHub Actions의 AWS 접근은 **OIDC + IAM Role**을 사용하고,  
> 각 주체에는 필요한 ECR 권한만 최소한으로 부여한다.

---

> **다음 설계 단계**
>
> **지금까지 결정한 CI 흐름을 하나의 Pipeline으로 정리한다.**

---

## 8. 최종 CI Pipeline

지금까지 결정한 Branch 전략, Repository별 검증 범위,  
Main 통합 규칙, CI 실행 시점, 배포 산출물 관리 기준을  
하나의 흐름으로 정리하면 다음과 같다.

```mermaid
flowchart TB

    FE["Frontend Repo<br/>feature/* 또는 fix/*"]
    BE["Backend Repo<br/>feature/* 또는 fix/*"]
    AI["AI Repo<br/>feature/* 또는 fix/*"]
    CL["Cloud Repo<br/>feature/* 또는 fix/*"]

    FE --> FEPR["Pull Request"]
    BE --> BEPR["Pull Request"]
    AI --> AIPR["Pull Request"]
    CL --> CLPR["Pull Request"]

    FEPR --> FECI["Frontend CI<br/>Test → Application Build"]
    BEPR --> BECI["Backend CI<br/>Test → Application Build → Docker Image Build"]
    AIPR --> AICI["AI CI<br/>Test → Docker Image Build"]
    CLPR --> CLCI["Cloud CI<br/>Docker Compose 설정 검증 → Nginx 설정 검증"]

    FECI --> FEM["Main Merge"]
    BECI --> BEM["Main Merge"]
    AICI --> AIM["Main Merge"]
    CLCI --> CLM["Main Merge"]

    FEM --> FEBUILD["최종 Main Commit 기준<br/>Frontend Build"]
    FEBUILD --> FEARTIFACT["Main Commit SHA 기준<br/>GitHub Actions Artifact 저장"]

    BEM --> BEIMG["최종 Main Commit 기준<br/>Docker Image Build"]
    BEIMG --> BETAG["Commit SHA Tag"]
    BETAG --> BEECR["Amazon ECR"]

    AIM --> AIIMG["최종 Main Commit 기준<br/>Docker Image Build"]
    AIIMG --> AITAG["Commit SHA Tag"]
    AITAG --> AIECR["Amazon ECR"]

    CLM --> CLOUDMAIN["운영 설정 기준<br/>docker-compose.yml / Nginx"]
```

### 최종 정리

현재 V1의 CI는 **Pull Request를 중심으로 각 Repository의 변경사항을 검증하고, 검증을 통과한 변경사항만 Main Branch에 통합하는 구조**로 설계하였다.

| Repository | PR 단계 검증 | Main Merge 이후 |
|---|---|---|
| **Frontend** | Test → Application Build | 최종 Main Commit 기준 Build → SHA 기준 GitHub Actions Artifact 저장 |
| **Backend** | Test → Application Build → Docker Image Build | 최종 Main Commit 기준 Image Build → SHA Tag → ECR 저장 |
| **AI** | Test → Docker Image Build | 최종 Main Commit 기준 Image Build → SHA Tag → ECR 저장 |
| **Cloud** | Docker Compose 설정 검증 → Nginx 설정 검증 | 운영 설정 기준으로 관리 |

> **V1 CI 핵심 기준**
>
> - Repository 내부 검증을 우선한다.
> - 검증을 통과한 변경사항만 Main에 통합한다.
> - Frontend Build 결과물은 Main Commit SHA 기준 GitHub Actions Artifact로 관리한다.
> - Backend / AI 배포 Image는 Main Commit SHA 기준으로 관리한다.
> - Frontend의 Production S3 반영과 Backend / AI의 EC2 반영은 **배포 단계로 분리한다.**
> - Cross-Repository Integration Test와 E2E 등 복잡한 자동화는 초기 V1 범위에서 제외한다.

결과적으로 현재 V1에서는  
**빠른 변경과 피드백 반영을 유지하면서, 반복적으로 필요한 검증과 배포 산출물 관리만 CI로 자동화한다.**

## 현재 CI 설계의 한계

현재 V1의 CI는 빠른 변경과 피드백을 위해  
각 Repository에서 필요한 Test와 Build를 중심으로 단순하게 구성하였다.

이를 통해 CI 실행 시간과 초기 구축·운영 부담을 줄일 수 있었지만,  
그만큼 일부 검증 범위는 제외하였다.

특히 Frontend / Backend / AI를 Repository별로 독립 검증하기 때문에  
각 구성요소 자체의 Test와 Build 성공은 확인할 수 있지만,

**여러 Repository가 함께 변경되었을 때 실제로 정상적으로 연동되는지까지 CI에서 자동으로 보장하지는 않는다.**

또한 초기 V1에서는 Integration Test, E2E Test, Lint와 같은 추가 검증을 최소화하였기 때문에  
실제 운영 환경이나 서비스 전체 흐름에서만 발생하는 문제는 CI 이후에 발견될 수 있다.

> **현재 Trade-off**
>
> V1에서는 **빠른 CI, 낮은 구축 비용, 단순한 운영 구조**를 얻는 대신  
> **Cross-Repository 통합 검증과 Production 수준의 강한 품질 검증 범위는 일부 포기하였다.**
>
> 이후 실제 운영에서 Repository 간 호환 문제나 배포 후 기능 오류가 반복될 경우  
> Integration Test / E2E Test 등의 검증 범위를 단계적으로 확대한다.