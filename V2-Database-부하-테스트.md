# V2 Database 부하 테스트

## 테스트 목적

V2의 저녁 피크인 `5.5 API RPS`에서 대표 조회와 쓰기 흐름이 작은 MySQL 후보를 처리할 수 있는지 먼저 확인했다. 이 결과는 실제 RDS 성능을 확정하는 시험이 아니라, 초기부터 큰 Database Instance가 필요한지 판단하기 위한 사전 검증이다.

## 무엇을 재현했는가

테스트 DB에는 건물 9,400개, 사용자 18,800명, 민원 42,300건을 가상 데이터로 적재했다. 사진·문서 원본은 S3에, Vector 데이터는 AI 영역에 분리하므로 MySQL에는 정형 운영 데이터와 Index만 저장하는 조건이다.

### 요청 구성

`k6`의 `constant-arrival-rate`로 5분 동안 `5.5 RPS`를 일정하게 발생시켰다. 응답이 늦어져도 목표 도착률을 유지하므로, 단순 순차 요청이 아닌 저녁 피크 유입을 재현한다.

| 사용자 흐름 | 비율 | 5분간 예상 요청 | 재현한 Database 작업 |
| --- | ---: | ---: | --- |
| 홈 | 45% | 약 743건 | 사용자·건물 Join, 민원 수·미확인 알림 수 조회 |
| 민원 목록 | 45% | 약 743건 | 사용자별 민원 최신순 목록, 알림 목록 조회 |
| 챗봇 | 6% | 약 99건 | 대화 문맥 조회, 사용자·AI 메시지 저장 |
| 민원 접수 | 2% | 약 33건 | 민원·처리 이력·알림·사용자 알림 저장 |
| 민원 상태 변경 | 2% | 약 33건 | 상태·처리 이력·알림·사용자 알림 저장 |

### Transaction 범위

| 흐름 | 읽기 | 쓰기 | 처리 방식 |
| --- | --- | --- | --- |
| 홈·민원 목록 | 사용자·건물·민원·알림 조회 | 없음 | 짧은 조회 2회 |
| 챗봇 | 대화방과 최근 문맥 조회 | 사용자·AI 메시지, 대화 시각 갱신 | AI 요청 전후 쓰기를 분리 |
| 민원 접수 | 사용자·건물 확인, 진행 중 민원 수 | 민원·처리 이력·알림·사용자 알림 | 4개 쓰기를 하나의 Transaction으로 Commit |
| 상태 변경 | 대상 민원 상태 확인 | 상태·처리 이력·알림·사용자 알림 | 4개 쓰기를 하나의 Transaction으로 Commit |

민원 접수와 상태 변경은 일부 행만 저장되면 안 되므로, 관련 쓰기를 하나의 Transaction으로 묶었다. 오류가 나면 Rollback하고 Connection을 반환한다.

### 챗봇의 5초 AI 대기

AI 응답은 최대 5초 안에 도착한다고 가정했다. 다만 이 대기 동안 Database Connection을 유지하면 동시 챗봇 요청이 늘 때 Connection Pool이 먼저 막힐 수 있다.

테스트는 **문맥 조회·사용자 메시지 저장 → Connection 반환 → 5초 Mock AI 대기 → AI 답변 저장** 순서로 구성했다. 즉, AI 대기는 API 응답 시간에는 포함하지만 Database Connection이나 Transaction 점유 시간에는 포함하지 않는다.

### 실제 조회 조건에 맞춘 Index

테스트에서는 PK·Foreign Key만 둔 빈 테이블이 아니라, 각 대표 SQL의 `WHERE`·`ORDER BY` 조건을 따라 보조 Index를 추가했다. 실제 Backend 담당자가 말한 “조회 조건과 정렬 조건에 맞는 추가 Index”를 최소 범위에서 반영한 것이다.

| 대상 흐름 | 반영한 Index | 대응하는 조회 |
| --- | --- | --- |
| 사용자·건물 | `users(building_id, role)` | 건물별 사용자·권한 조건 |
| 최근 대화 | `conversations(user_id, last_message_at DESC)` | 사용자별 가장 최근 대화방 |
| 대화 문맥 | `chat_messages(conversation_id, created_at DESC)` | 대화방별 최근 10개 메시지 |
| 입주민 민원 목록 | `complaints(resident_id, created_at DESC)` | 사용자별 민원 최신순 목록 |
| 관리자 민원 조회 후보 | `complaints(building_id, status, updated_at DESC)` | 건물·상태별 민원 최신순 조회 |
| 민원 이력 | `complaint_status_history(complaint_id, created_at DESC)` | 특정 민원의 처리 이력 |
| 알림 | `notifications(building_id, created_at DESC)`<br>`user_notifications(user_id, created_at DESC)` | 건물 알림과 사용자별 최신 알림 |

Index는 읽는 행 수와 정렬 비용을 줄여 조회 지연·CPU 사용량을 낮출 수 있다. 반대로 민원·메시지·알림을 저장하거나 변경할 때는 해당 Index도 함께 갱신된다. 따라서 이 테스트는 조회만 빠르게 만든 조건이 아니라, Index 갱신이 포함된 쓰기 Transaction도 함께 실행했다.

## 서비스와의 유사성 및 남는 차이

### 반영한 조건

| 관점 | 테스트에서 반영한 내용 |
| --- | --- |
| 데이터 규모 | 건물 9,400개, 사용자 18,800명, 민원 42,300건을 적재 |
| 요청 형태 | 홈·민원 목록·챗봇·민원 접수·상태 변경의 읽기·쓰기 조합 |
| 정합성 | 민원·처리 이력·알림·사용자 알림을 하나의 Transaction으로 저장하고 실패 시 Rollback |
| 조회 성능 | 실제 대표 조회의 필터·최신순 정렬에 맞춘 복합 Index |
| AI 흐름 | 5초 Mock AI 대기와, 대기 중 Connection 반환 |
| 동시 Connection | Backend 전체 상한을 가정한 Pool 최대 20개 |
| 피크 방식 | 5분간 5.5 RPS를 일정 도착률로 유지 |

### 아직 같은 조건으로 재현하지 못한 범위

| 남는 차이 | 현재 결과에 미치는 의미 | 실제 RDS 검증에서 확인할 것 |
| --- | --- | --- |
| Spring·HikariCP·Fargate Task 2개 | 로컬은 Node.js API 1개가 Pool 20개를 열어 합산 상한만 근사 | Task별 HikariCP 대기 시간과 두 Task의 합산 Connection 수 |
| 최종 SQL·Index | 실제 API의 Join·필터·정렬 조건은 구현 뒤 달라질 수 있음 | `EXPLAIN ANALYZE`, Slow Query, 실제 P95 |
| 실제 데이터 분포 | 테스트 데이터는 건물·민원을 비교적 고르게 적재했으며, 운영 데이터의 날짜·상태 쏠림을 모두 재현하지 않음 | 이전 데이터와 운영 데이터의 분포를 반영한 재시험 |
| 문서 처리 Worker | 아직 구현 전인 비동기 문서 처리 쓰기는 포함하지 않음 | Worker 동시 처리·재시도 시 쓰기 부하 |
| 지역 단위 단기 피크 | `22.4 RPS`와 피크 시 쓰기 비율 증가는 이번 기본 피크 시험 범위 밖 | 실제 사용자 흐름 비율로 별도 피크 시험 |
| RDS 환경 | Docker CPU·Memory는 근사값이며 gp3 I/O·CPU Credit은 재현하지 않음 | CPU Credit, FreeableMemory, IOPS, DatabaseConnections |

따라서 이번 결과로 말할 수 있는 것은 **현재 가정한 저녁 피크와 대표 흐름에서는 큰 초기 DB 사양이 필요하다는 신호가 없었다**는 점이다. 반면 Pool 20개가 포화되는 한계, 실제 SQL의 실행 계획, RDS에서의 I/O 병목은 구현·배포 뒤의 검증 대상으로 남는다.

### 데이터 용량 가정

이미지와 건물 문서 원본은 S3, Vector 데이터는 AI 영역에 분리하므로 이 테스트의 MySQL에는 정형 운영 데이터와 Index만 저장한다.

| 항목 | 산정 기준 | 월 증가량 |
| --- | --- | ---: |
| 대화 메시지 | 월 AI 호출 약 17.8만 회 × 사용자·AI 메시지 2건 × 메시지당 100자 | 약 0.27~0.36GiB |
| 민원·처리 이력·알림 | 월 민원 약 42,300건과 상태 변경에 따라 생성 | 대화 데이터보다 작은 보조 증가량으로 보고, 실제 Schema·Index 구현 뒤 재측정 |
| 사진·문서 원본 | S3에 분리 저장 | MySQL Storage에 포함하지 않음 |
| Vector 데이터 | AI 영역에 분리 저장 | MySQL Storage에 포함하지 않음 |

`0.27~0.36GiB`는 메시지 본문뿐 아니라 행·Index 여유를 포함한 설계 추정치다. 초기 `20GiB`가 충분한지 최종 확정할 때는 V1 이전 직전 `information_schema.tables`로 테이블 데이터와 Index의 실제 사용량을 확인한다.

## Connection Pool은 어떻게 제한했는가

테스트용 API Container는 Node.js `mysql2` Pool을 사용하고, 최대 Connection을 `20개`로 제한한다. MySQL Connection을 요청마다 새로 만들거나 무제한으로 늘리지 않고, 사용을 마친 Connection을 Pool에 반환하는 조건이다.

| 설정 | 테스트 값 | 의미 |
| --- | ---: | --- |
| API Container | 1개 | DB 관점의 합산 Connection 상한을 우선 근사 |
| API Pool 최대 Connection | 20개 | V2에서 DB가 받을 최대 동시 Connection의 초기 검증 상한 |
| Pool 대기 | 허용 | 20개가 모두 사용 중이면 새 Connection 대신 대기 |
| Pool 대기열 상한 | 없음 | Connection 부족을 오류로 숨기지 않고 지연·오류로 관찰 |
| Micro 근사 MySQL `max_connections` | 60개 | 최소 후보의 Connection 허용량을 근사 |
| Small 근사 MySQL `max_connections` | 120개 | API Pool보다 충분히 크게 설정 |
| Medium 근사 MySQL `max_connections` | 280개 | 더 큰 후보의 기본 허용량을 근사 |

최대 50개의 k6 Virtual User가 동시에 요청을 만들 수 있으므로, DB 작업이 순간적으로 20개를 넘으면 API Pool에서 대기한다. 이 조건은 **챗봇 대기 중 Connection을 반환하는 구조가 Pool 고갈을 피하는지** 확인하기 위한 것이다.

로컬은 API Container 하나로 20개를 열므로, DB가 받는 합산 동시 Connection 수는 근사하지만 **Task별 Pool이 각각 어떻게 소진되는지**까지 재현하지는 못한다. 실제 V2는 최소 2개의 Fargate Backend Task로 동작하므로, 실제 Spring Backend의 HikariCP 최대 Pool 수와 두 Task의 합산 Connection 수는 구현 뒤 RDS에서 다시 검증한다.

## 검증 범위와 한계

이번 테스트는 실제 Backend의 최종 SQL, 추가 Index, Join 조건, 문서 처리 Worker의 쓰기 흐름을 모두 반영한 최종 시험은 아니다. 또한 로컬 Docker의 CPU·디스크 특성은 RDS와 다르므로 아래 결과만으로 RDS의 절대 성능이나 최종 사양을 확정하지 않는다.

실제 RDS 배포 전에는 구현된 SQL과 2개 Backend Task의 Connection Pool 설정을 반영해 같은 피크 시나리오를 다시 실행한다. 이때 CPU Credit, FreeableMemory, DatabaseConnections, Read/Write IOPS, Pool 대기 시간, 핵심 API P95를 함께 확인한다.

## 5.5 RPS 기본 피크 결과

세 후보 모두 **API Pool 최대 20개** 조건에서 5분 동안 `5.5 RPS`를 유지했다. 챗봇의 5초 Mock AI 대기는 포함했지만, Database 중심 API의 P95는 챗봇 응답 시간과 분리했다.

### 후보별 근사 환경

| 후보 | CPU / Memory | InnoDB Buffer Pool | 목적 |
| --- | --- | ---: | --- |
| `db.t4g.micro` | 2 vCPU / 1 GiB | 384 MiB | 최소 메모리에서도 기본 피크가 가능한지 확인 |
| `db.t4g.small` | 2 vCPU / 2 GiB | 768 MiB | 초기 운영 사양 후보 |
| `db.t4g.medium` | 2 vCPU / 4 GiB | 1,792 MiB | Small보다 큰 상시 사양이 필요한지 확인 |

Docker MySQL의 CPU·Memory·Buffer Pool을 후보별로 제한했다. 로컬 디스크 I/O는 RDS gp3와 같지 않으므로 IOPS 수치는 이 테스트의 결론으로 사용하지 않았다.

### 측정 기준

| 지표 | 기준 | 확인하려는 내용 |
| --- | --- | --- |
| 오류율 | 1% 미만 | Connection·Transaction 오류 없이 처리되는지 |
| 홈·목록 P95 | 200 ms 미만 | 기본 조회 지연이 과도하지 않은지 |
| 민원 접수·상태 변경 P95 | 500 ms 미만 | Transaction 쓰기 흐름이 지연되지 않는지 |
| 챗봇 P95 | 5,500 ms 미만 | 5초 AI 대기와 DB 저장을 포함한 응답 흐름 |
| DB 중심 API 합산 P95 | 200 ms 미만 | AI 대기를 제외한 DB/API 지연 비교 |

### 결과와 해석

| 후보 | 총 요청 수 / 평균 처리량 | 오류율 | DB 중심 API P95 | 현재 판단 |
| --- | --- | ---: | ---: | --- |
| `db.t4g.micro` | 1,650건 / 5.50 RPS | 0% | 9.92 ms | 기본 피크는 처리했다. 그러나 1 GiB 환경에서 Buffer Pool이 384 MiB에 불과해, 실제 Schema·Index·Join·데이터 누적을 반영할 운영 여유는 작다. |
| `db.t4g.small` | 1,650건 / 5.50 RPS | 0% | 9.83 ms | 기본 피크를 처리하면서 Micro보다 Memory·Buffer Pool 여유를 확보했다. 초기 RDS 후보로 둔다. |
| `db.t4g.medium` | 1,651건 / 5.50 RPS | 0% | 8.08 ms | Small보다 큰 Memory를 제공하지만, 이번 기본 피크에서는 그 차이가 지연 개선으로 나타나지 않았다. 시작 사양으로는 과도하다. |

Medium의 P95가 가장 낮았지만, Small과의 차이는 `1.75 ms`다. 이 정도의 짧은 지연 차이는 로컬 Container 스케줄링·캐시 상태·측정 분산의 영향을 받을 수 있다. 여기서 의미 있는 판단은 **Medium이 필요한 병목이 나타나지 않았고, Micro는 실제 운영 여유가 작다**는 점이다.

> **초기 후보**
>
> V2 RDS MySQL은 `db.t4g.small`을 우선 후보로 둔다. 다만 실제 구현 SQL과 RDS 지표로 검증하기 전의 시작점이며, 최종 확정 사양은 아니다.

<details>
<summary>지역 단위 피크와 쓰기 유실 영향은 어떻게 추가 검증하는가</summary>

전체 API RPS만으로는 복구 불가 구간에 영향을 받는 기록 수를 알 수 없다. 조회는 Database 쓰기를 만들지 않고, 챗봇·민원 접수·상태 변경은 한 요청에서 여러 행을 변경하거나 하나의 Transaction으로 함께 저장할 수 있기 때문이다.

| 상황 | 전체 API RPS | 5분간 전체 요청 수 | 확인할 값 |
| --- | ---: | ---: | --- |
| 평상시 | 1.7 | 약 510건 | 조회와 쓰기의 기본 비율 |
| 저녁 피크 | 5.5 | 약 1,650건 | 챗봇·민원 등록이 만드는 쓰기 Transaction 수 |
| 지역 단위 피크 | 22.4 | 약 6,720건 | 민원·챗봇 비율 증가 시 최신 복구 불가 구간의 영향 |

후속 검증에서는 API 명세를 기준으로 각 흐름의 비율과 요청당 Transaction 수를 정하고, 다음 식으로 유실 가능 기록의 범위를 계산한다.

```text
복구 불가 구간의 쓰기 Transaction 수
= 전체 RPS × 쓰기 요청 비율 × 요청당 Transaction 수 × 복구 시점 지연
```

이 값은 RDS Single-AZ의 복구 가능 시점 이후에 영향을 받을 수 있는 최대 범위를 이해하기 위한 추정치다. 실제 장애 시에는 RDS의 `LatestRestorableTime`을 확인하며, 이를 정확히 5분 RPO로 보장하지 않는다.

</details>
