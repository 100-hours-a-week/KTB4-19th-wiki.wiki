# V2 EC2 MySQL Multi-AZ 운영 설계

## 설계 목적

V2 MySQL은 서로 다른 AZ에 Primary와 Replica를 두고, MySQL 비동기 복제로 운영한다. 이 문서는 메인 설계에서 결정한 복제 구조를 실제 배포·운영 가능한 절차로 구체화한다.

현재 선택은 최신 기록의 절대 무손실을 보장하지 않는다. Primary 성공 처리 뒤 Replica에 반영되기 전 장애가 발생하면 일부 최신 기록은 유실될 수 있다. 다만 V2의 낮은 쓰기 요청량에서는 이 위험을 수용하고, Single-AZ 복원보다 빠른 장애 전환과 전체 이력 복구를 확보한다.

## 현재 운영 원칙

| 항목 | V2 원칙 |
| --- | --- |
| Database 역할 | Primary는 모든 쓰기와 즉시 정합성이 필요한 조회를 처리한다. Replica는 장애 전환용 복제본으로 시작한다. |
| 복제 방식 | Primary의 Binary Log를 Replica가 비동기로 수신·적용한다. |
| 장애 전환 | 초기에는 자동 승격 대신 운영자 승인 방식으로 전환한다. |
| 데이터 보호 | Replica와 별도로 전체 백업·Binary Log를 원격 저장소에 보관한다. |
| 보호 한계 | 짧은 Replica lag 구간의 최신 기록 유실 가능성은 수용한다. |
| 확장 | 지속적인 읽기 병목이 확인될 때만 Replica의 조회 활용을, 지속적인 쓰기 병목이 확인될 때만 Sharding을 검토한다. |

## 1. Primary·Replica 배치와 복제 구조

```text
AZ-A                                              AZ-B
┌──────────────────────┐                          ┌──────────────────────┐
│ EC2 MySQL Primary    │  Binary Log / GTID       │ EC2 MySQL Replica    │
│ - 쓰기 처리          │ ───────────────────────> │ - 비동기 복제        │
│ - 즉시 정합성 조회   │                          │ - 장애 전환 대기     │
└──────────────────────┘                          └──────────────────────┘
           ▲                                                   │
           │                                                   │
           └──── ECS Fargate API Backend ──────────────────────┘
                    평상시에는 Primary만 연결
```

- Primary와 Replica는 서로 다른 Private Subnet·AZ에 둔다.
- API Backend는 평상시 Primary에만 연결한다. Replica를 일반 조회에 연결하지 않아 복제 지연으로 인한 오래된 조회를 만들지 않는다.
- 두 MySQL은 같은 MySQL 버전·문자셋·시간대·Schema를 사용한다.
- MySQL 포트는 API Backend와 Replica 간 복제 통신, 관리용 접근 경로에만 허용한다.

### 복제 기반 설정

복제는 아래 상태가 모두 유지될 때 정상으로 본다.

| 구성 요소 | 역할 |
| --- | --- |
| Binary Log | Primary에서 발생한 변경 Transaction을 Replica에 전달하는 실제 변경 기록 |
| GTID | 각 Transaction의 고유 식별자. Replica가 어디까지 적용했는지 확인하고 재구성할 때 사용 |
| Relay Log | Replica가 Primary에서 받은 변경을 적용 전 임시로 보관하는 로그 |
| TLS 복제 연결 | Primary와 Replica 사이의 복제 통신을 암호화 |

배포 전에는 `server_id`, `log_bin`, GTID, GTID 일관성, Relay Log, Binary Log 보존 기간, 복제 전용 계정·권한을 코드화된 MySQL 설정으로 관리한다. 정확한 Parameter 값은 MySQL 버전과 실제 검증 환경에서 확정한다.

## 2. 평상시 관측

복제가 실행 중이라는 사실만으로 장애 전환 가능 상태를 보장하지 않는다. Replica가 충분히 최신 상태인지, 복제 오류가 없는지, 복구에 필요한 로그가 남아 있는지를 함께 확인한다.

| 확인 항목 | 확인 이유 | 이상 시 1차 대응 |
| --- | --- | --- |
| Replica lag | Primary와 Replica 사이 최신 기록 차이 확인 | 지연 원인을 MySQL·디스크·네트워크·긴 Transaction 기준으로 확인 |
| 복제 I/O·SQL 오류 | 로그 수신 또는 적용이 멈춘 상태 확인 | 오류 원인 해결 후 GTID 상태를 확인하고 복제를 재개 |
| Binary·Relay Log 용량 | 로그 누적으로 디스크가 먼저 소진되는 상황 방지 | 보존 기간과 디스크 용량을 조정하고 오래된 로그 삭제 전 Replica 상태 확인 |
| CPU·Memory·EBS I/O | Primary·Replica 중 자원 병목 확인 | Query·Index·Connection을 점검하고 지속 부족 시 Instance·Storage 상향 |
| Slow Query·Lock wait | 특정 SQL·Transaction이 복제 지연 또는 요청 지연을 만드는지 확인 | Backend 팀과 Query·Index·Transaction 범위 개선 |
| 백업 성공 여부 | Replica 외 별도 복구 경로 유지 | 백업 실패 원인과 원격 저장소 보존 상태를 확인 |

Replica lag가 수 초 이상 반복되거나 복제 오류가 발생하면, 단순 경보로 끝내지 않는다. 최신 기록 유실 가능 범위가 V2의 수용 기준을 넘는지 확인하고, 원인을 해결할 때까지 장애 전환 가능 상태로 보지 않는다.

### Slow Query·Lock wait 관측 경로

RDS도 느린 SQL을 자동으로 고쳐 주지는 않는다. 다만 RDS는 CloudWatch·Database Insights 같은 관측 경로가 관리형으로 제공된다. EC2 MySQL에서는 MySQL 로그를 생성하고, 보관·전송·경보까지 팀이 직접 구성해야 한다.

```text
MySQL Slow Query Log 생성
→ EC2 로그 파일 기록
→ CloudWatch Logs 전송
→ Slow Query·Lock wait·Replica lag 경보
→ Backend 팀의 Query·Index·Transaction 개선
```

| 구성 | V2 운영 방향 |
| --- | --- |
| MySQL Slow Query Log | `slow_query_log`, `long_query_time`, 로그 파일 위치를 설정해 기준 시간을 넘는 SQL을 기록한다. |
| Lock wait 분석 | `performance_schema`와 MySQL `sys` 스키마로 오래 대기한 Transaction과 SQL을 확인한다. |
| 로그 전송·보존 | CloudWatch Agent로 로그 파일을 CloudWatch Logs에 전송하고, 로그 회전·보존 기간을 정해 EC2 디스크가 소진되지 않게 한다. |
| 개선 책임 | Index·실행 계획·Join·정렬·Transaction 범위 개선은 Backend 팀과 함께 수행한다. |

느린 SQL 또는 Lock wait이 길어지면 Primary 처리 여유가 줄고, Binary Log를 Replica가 적용하는 속도도 늦어질 수 있다. 따라서 이는 API 지연 문제이면서 동시에 Replica lag와 최신 기록 유실 가능 범위를 키우는 운영 신호다.

## 3. 장애 전환 설계

### 전환 방식: 운영자 승인 Failover

초기에는 자동 Failover를 사용하지 않는다. Primary 연결 실패가 MySQL·EC2·AZ 장애인지, 운영 도구와 Primary 사이의 네트워크 단절인지 자동으로 확정하기 어렵기 때문이다. 살아 있는 Primary를 장애로 오판한 뒤 Replica를 승격하면 두 Database가 동시에 쓰기를 받는 Split-brain이 발생할 수 있다.

따라서 경보는 자동으로 발생시키되, 승격은 운영자가 Primary 상태와 Replica 복제 상태를 확인한 뒤 승인한다.

```text
Primary 장애 경보
→ Primary·AZ·네트워크 상태 확인
→ 기존 Primary 쓰기 차단(Fencing)
→ Replica의 마지막 적용 상태 확인
→ Replica 승격
→ Backend DB Endpoint를 새 Primary로 전환
→ 민원 조회·등록·상태 변경 검증
```

기존 Primary가 실제로 살아 있는 상태에서 Replica를 승격하면 두 Database가 동시에 쓰기를 받을 수 있다. 이때 민원·상태 변경이 서로 다르게 쌓이는 **Split-brain**이 발생하며, 어느 기록을 남길지 사후에 수작업으로 판단해야 할 수 있다. 따라서 Primary 상태를 확실히 확인할 수 없는 경우에는 서비스 중단이 길어지더라도 승격을 서두르지 않는다.

### Fencing 원칙

Replica를 승격하기 전, 기존 Primary가 더 이상 쓰기를 받을 수 없음을 확인해야 한다.

- EC2 중지·격리 또는 네트워크 경로 차단으로 기존 Primary의 쓰기 경로를 차단한다.
- Backend가 기존 Primary로 재연결하지 못하도록 DB Endpoint 전환 순서를 통제한다.
- 단순 MySQL `read_only` 설정만으로 차단이 됐다고 판단하지 않는다. Primary에 접속하지 못하는 상황에서는 설정 변경 자체를 보장할 수 없기 때문이다.

## 4. Backend 연결 전환

### 선택: Private DNS 기반 Primary Endpoint

Backend는 DB IP를 코드에 직접 저장하지 않고, Private Hosted Zone의 고정 이름(예: `mysql-primary.internal`)으로 Primary에 연결한다. Failover 때 Replica를 승격한 뒤 이 DNS Record가 새 Primary의 Private IP를 가리키도록 변경한다.

| 검토 방식 | V2 판단 | 이유 |
| --- | --- | --- |
| Secret 변경 후 Fargate 재배포 | 보조 복구 수단 | 변경은 단순하지만 새 Task 준비 시간만큼 서비스 재개가 늦어진다. |
| **Private DNS 전환** | **선택** | Backend 설정을 바꾸지 않고 DB 접속 대상만 새 Primary로 바꿀 수 있다. |
| 별도 DB Proxy | 도입 보류 | Proxy도 고가용성·관측·비용을 별도로 설계해야 하므로 현재는 운영 대상을 늘리지 않는다. |

DNS TTL은 짧은 값으로 두고, Failover 뒤 기존 Connection이 끊기면 새 Connection 생성 시 새 Primary 주소를 다시 조회하도록 JVM DNS 캐시 정책도 함께 설정한다. DNS 전환 뒤에도 Task가 새 Primary에 재연결하지 못하면 ECS Service의 롤링 재배포를 보조 수단으로 사용한다.

### HikariCP와 요청 재시도 원칙

HikariCP는 Backend가 재사용할 DB Connection을 보관하는 Pool이다. Failover로 기존 Connection이 끊기면 이를 비정상 Connection으로 폐기하고 새 Connection을 만든다. **HikariCP는 민원 등록 같은 Database Transaction을 안전하게 재시도하지 않는다.**

| 상황 | V2 처리 원칙 |
| --- | --- |
| 새 Connection 생성 실패 | HikariCP의 짧은 Connection 대기 시간 뒤 요청을 일시 실패 처리하고, 새 Primary 전환 뒤 다시 연결한다. |
| 읽기 요청 실패 | 연결 전환이 끝난 뒤 제한된 횟수로 재시도할 수 있다. |
| 민원 등록·상태 변경 실패 | 성공 여부가 불명확한 Transaction을 서버가 무조건 재실행하지 않는다. 중복 생성 방지를 위한 요청 ID·Unique 제약을 두고, 같은 요청을 안전하게 다시 처리할 수 있게 한다. |
| DNS 전환 뒤에도 재연결 실패 | HikariCP 상태를 확인하고 필요 시 ECS Service 롤링 재배포로 새 Task에서 연결을 다시 만든다. |

따라서 Endpoint 전환은 아래 순서로 수행한다.

```text
기존 Primary Fencing
→ Replica 승격
→ Private DNS를 새 Primary로 변경
→ 기존 Connection 오류 감지·폐기
→ HikariCP가 새 Primary Connection 생성
→ 민원 조회·등록·상태 변경 검증
```

DB Endpoint 전환은 MySQL 승격만큼 중요하다. 새 Primary가 정상이어도 Backend가 옛 Primary에 연결돼 있으면 서비스는 복구되지 않는다.

### Failover 중 사용자 요청 처리

Failover 동안 기존 DB Connection이 끊기면, 사용자 요청은 일시적으로 실패하거나 결과를 받지 못할 수 있다. 특히 쓰기 요청은 Database에는 저장됐지만 응답을 보내기 전에 연결이 끊길 수 있으므로, 단순 재시도만으로는 안전하지 않다.

| 요청 종류 | Failover 중 사용자 경험 | Backend 처리 원칙 |
| --- | --- | --- |
| 조회 | 짧은 로딩 뒤 재조회가 필요할 수 있음 | 새 Connection이 만들어진 뒤 제한된 횟수로 재시도한다. 계속 실패하면 일시적 장애 안내를 보여 준다. |
| 민원 등록 | 접수 결과를 바로 받지 못할 수 있음 | 요청 ID로 기존 처리 결과를 확인한 뒤, 없을 때만 저장한다. |
| 민원 상태 변경 | 변경 성공 여부가 불명확할 수 있음 | 요청 ID와 대상 상태를 기준으로 중복 변경 여부를 확인한다. |
| 챗봇 메시지 저장 | 사용자가 같은 메시지를 다시 보낼 수 있음 | 클라이언트 메시지 ID를 기준으로 이미 저장된 메시지인지 확인한다. |

#### 쓰기 요청의 멱등 처리

Frontend는 민원 등록·상태 변경·챗봇 메시지 전송마다 UUID 형태의 요청 ID를 한 번 만들고, 네트워크 재시도에도 같은 ID를 사용한다. Backend는 이 값을 MySQL의 요청 기록 또는 도메인 데이터에 함께 저장하고 Unique 제약으로 중복 저장을 막는다.

```text
사용자 요청(request_id=A)
→ DB 저장은 성공
→ 응답 전 Connection 단절
→ 사용자가 같은 request_id=A로 재시도
→ Backend가 기존 기록 확인
→ 새 민원을 만들지 않고 기존 처리 결과 반환
```

같은 요청 ID로 다른 내용이 들어오면 중복 요청으로 처리하지 않고 오류로 반환한다. 이 규칙이 있어야 Failover 중 "저장됐지만 실패로 보인 요청"과 "실제로 저장되지 않은 요청"을 구분할 수 있다.

사용자 화면은 쓰기 요청이 즉시 확정되지 않을 때 단순 실패 대신 **처리 결과 확인 중** 상태를 보여 준다. 이후 같은 요청 ID로 결과를 조회하거나 재시도해 최종 접수·변경 여부를 확인한다.

## 5. 백업과 복구

Replica는 잘못된 삭제, 잘못된 Migration, 양쪽 AZ 장애를 막지 못한다. 이 변경도 Replica에 복제될 수 있으므로, 복제본과 분리된 백업 경로가 필요하다.

V2의 Database 복구 기준은 **MySQL 전체 백업과 Binary Log의 S3 보관**으로 둔다. EBS Snapshot은 디스크 자체를 복원하는 보조 수단이지만, 실행 중인 MySQL의 일관된 복구 기준점으로 사용하지 않으며 V2의 필수 복구 경로에는 포함하지 않는다.

```text
MySQL 전체 백업 → S3
Binary Log      → S3

복구 시
전체 백업 복원 → 이후 Binary Log를 순서대로 적용 → 원하는 시점까지 복구
```

| 보호 대상 | 운영 방향 |
| --- | --- |
| 전체 Database | MySQL 전체 백업 파일을 정기적으로 S3에 보관하고, 새 EC2에서 실제 복원 가능한지 검증한다. |
| 최신 변경 | 회전되어 더 이상 변경되지 않는 Binary Log 파일을 S3에 보관해, 전체 백업 이후의 변경을 재적용할 수 있게 한다. |
| 위험한 변경 전 | Schema Migration·대규모 설정 변경 전 수동 백업 기준점을 남긴다. |
| 복구 훈련 | 실제 복원 시간, 복구 가능한 최신 시점, 핵심 민원 흐름 검증 결과를 기록한다. |

전체 백업 주기·Binary Log 회전 및 S3 업로드 주기·보존 기간은 데이터 증가량과 복구 목표를 확인한 뒤 별도로 확정한다.

## 6. 장애 후 정상화

Failover 직후에는 새 Primary만 남아 다시 단일 장애 지점이 될 수 있다. 기존 Primary를 즉시 다시 서비스에 연결하지 않고, 새 Primary의 상태를 기준으로 Replica를 재구성한다.

```text
기존 Primary 상태·데이터 확인
→ 새 Primary 기준으로 기존 Primary 초기화
→ Replica로 복제 재연결
→ GTID·복제 지연·백업·경보 확인
→ Multi-AZ 복제 구조 복원
```

기존 Primary에 남은 독립 변경이 있을 수 있으므로, 단순 재시작만으로 Replica에 다시 붙이지 않는다. GTID와 데이터 상태를 확인한 뒤 새 Primary를 기준으로 재구성한다.

## 7. 배포 전 검증 항목

| 검증 항목 | 확인할 결과 |
| --- | --- |
| 정상 복제 | Primary 변경이 Replica에 정상 적용되고 Replica lag가 기준 범위 안에 있음 |
| Primary 장애 전환 | Primary 차단 뒤 Replica 승격과 Backend 연결 전환이 정상 수행됨 |
| 네트워크 분할 | 기존 Primary가 살아 있는 상태에서 잘못된 승격이 발생하지 않음 |
| Backend 재연결 | 기존 Connection이 끊긴 Task가 새 Primary로 재연결됨 |
| 복제 재구성 | Failover 뒤 새 Replica를 만들고 Multi-AZ 상태가 복원됨 |
| 백업 복구 | 원격 백업과 Binary Log로 새 EC2에 복원 가능함 |

## 결정 상태

| 구분 | 상태 |
| --- | --- |
| 설계에서 확정 | EC2 MySQL Primary·Replica를 서로 다른 AZ에 배치, 비동기 복제, 운영자 승인 Failover, Replica를 장애 전환용으로 사용, Private DNS 기반 Endpoint 전환, 끊긴 Connection 재연결과 요청 ID 기반 쓰기 멱등 처리 |
| 배포 전 검증·수치 확정 | 실제 Instance·EBS 시작 사양, MySQL 설정값, Replica lag 경보 기준, 전체 백업·Binary Log 보존 기간, DNS TTL·JVM DNS 캐시, HikariCP timeout·Pool 세부 값 |
| 성장 뒤 검토 | Replica 조회 활용, 동기 수준 복제 또는 RDS Multi-AZ 전환, `building_id` 기반 Sharding |
