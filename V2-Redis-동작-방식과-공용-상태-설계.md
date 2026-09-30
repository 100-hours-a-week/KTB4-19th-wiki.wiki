# V2 Redis 동작 방식과 공용 상태 설계

이 문서는 Redis가 여러 API Backend Task 사이에서 어떻게 동작하는지 학습하고, 그 이해를 바탕으로 집사이 V2에서 Redis를 공용 상태 저장소로 사용하는 범위를 정리한 문서다.

## 1. Redis는 무엇인가

Redis는 실행 중인 데이터를 주로 메모리(RAM)에 두고, 여러 애플리케이션이 네트워크로 접속해 읽고 쓸 수 있는 **In-memory Data Store**다.

```text
Fargate Task A ─┐
Fargate Task B ─┼── TCP 연결 ── Redis Server
Fargate Task C ─┘
```

각 Task의 메모리는 서로 분리되어 있지만, Redis에 둔 데이터는 모두 같은 값을 본다. 따라서 Redis는 여러 Task가 공유해야 하지만 오래 보관할 필요는 없는 상태에 적합하다.

```text
MySQL
→ 민원·대화·알림처럼 반드시 보존할 운영 원본

Redis
→ 요청 횟수, 짧은 만료 상태, 현재 Task들에 전달할 즉시 이벤트
```

Redis는 String만 저장하는 단순 Key-Value 저장소가 아니라, 자료구조와 해당 자료구조를 조작하는 명령을 함께 제공하는 서버다.

## 2. 요청이 Redis에 도착하고 처리되는 과정

각 Backend Task는 Redis와 TCP 연결을 맺고 명령을 보낸다.

```text
Task A → INCR rate:chat:user:42
Task B → PUBLISH sse-events {...}
Task C → GET rate:chat:user:42
```

Redis 내부의 처리 흐름은 다음처럼 이해할 수 있다.

```text
1. 여러 Task의 요청이 TCP로 Redis에 도착
2. 운영체제 TCP 수신 버퍼와 Redis Client별 입력 버퍼에 대기
3. Redis Event Loop가 명령을 읽고 해석
4. 메인 명령 실행 영역이 명령 하나를 끝까지 실행
5. 결과를 해당 Client의 출력 버퍼에 기록해 반환
```

여러 요청은 동시에 도착할 수 있지만, 일반 Redis 명령의 실행은 직렬화된다. Redis의 핵심은 **여러 Client 연결을 받되, Key를 변경하는 일반 명령은 메인 명령 실행 스레드가 하나씩 실행한다**는 모델이다.

```text
Task A의 INCR 실행 완료
→ Task B의 INCR 실행 완료
→ Task C의 GET 실행
```

`INCR`은 Redis 내부에서 “현재 값 읽기 → 1 증가 → 새 값 저장 → 결과 반환”을 수행한다. 메인 명령 실행 스레드는 이 명령 함수 전체가 끝날 때까지 다음 명령 함수를 실행하지 않는다.

```text
초기 값: 5

Task A의 INCR
  5 읽기 → 6 계산 → 6 저장 → 결과 6 반환
  └─ 이 과정 중 Task B의 명령 실행 불가

Task B의 INCR
  6 읽기 → 7 계산 → 7 저장 → 결과 7 반환
```

따라서 `GET → 애플리케이션 계산 → SET`처럼 여러 명령으로 나눴을 때 생기는 Lost Update가 `INCR` 하나 안에서는 발생하지 않는다. 이는 Key마다 Lock을 획득·해제하는 방식이 아니라, **명령 실행 자체를 하나씩 끝내는 싱글 스레드 기반 직렬 실행 모델**로 보장되는 원자성이다.

최신 Redis가 “여러 스레드”를 활용한다는 말은 네트워크에서 요청을 읽거나 응답을 쓰는 I/O 작업에 여러 스레드를 쓸 수 있다는 뜻이다. 이는 여러 Client 연결의 입출력 효율을 높이기 위한 것이며, 일반 명령 실행 중에 다른 `INCR`이 끼어들 수 있다는 뜻은 아니다.

```text
여러 Task 요청 도착·네트워크 I/O   → 동시에 처리될 수 있음
Redis 일반 명령 실행               → 메인 스레드가 하나씩 끝까지 처리
```

따라서 짧은 `INCR`은 빠르게 다음 명령으로 넘어가지만, 오래 걸리는 Lua Script나 무거운 명령은 끝날 때까지 다른 Redis 명령도 기다리게 한다.

## 3. 자료구조는 명령이 결정한다

Redis가 값을 보고 자료구조를 자동 선택하지 않는다. Backend가 어떤 명령을 실행하느냐가 Key의 자료구조를 정한다.

| 자료구조 | 생성·조작 명령 예시 | 성격 | V2 관련 사용 |
| --- | --- | --- | --- |
| String | `SET`, `GET`, `INCR` | 텍스트·숫자 하나 | Rate Limit 카운터 |
| Hash | `HSET`, `HGET` | 하나의 Key 안 필드-값 묶음 | 향후 세션·상태 후보 |
| Set | `SADD`, `SISMEMBER` | 중복 없는 값 집합 | 접속 사용자 집합 후보 |
| Sorted Set | `ZADD`, `ZRANGE` | 점수 기준 정렬 집합 | Sliding Window Rate Limit 후보 |
| Stream | `XADD`, `XREADGROUP` | 보관되는 순서형 이벤트 로그 | 재시도 Worker Queue 후보 |
| Pub/Sub Channel | `PUBLISH`, `SUBSCRIBE` | 저장하지 않는 실시간 방송 | SSE Task 간 이벤트 전달 |

이미 String으로 만든 Key에 Hash 명령을 사용하면 Redis는 자동 변환하지 않고 `WRONGTYPE` 오류를 반환한다.

```text
SET user:42 "hello"        → String
HSET user:42 name "max"    → 오류
```

## 4. `INCR`이 원자적으로 동작하는 이유

Rate Limit을 애플리케이션에서 `GET → 계산 → SET`으로 구현하면 여러 Task의 요청이 섞일 수 있다.

```text
현재 값: 0

Task A: GET → 0
Task B: GET → 0
Task A: 로컬에서 0 + 1, SET 1
Task B: 로컬에서 0 + 1, SET 1

최종 값: 1  ← 실제 요청은 2번이지만 하나가 사라짐
```

반면 Redis `INCR`은 읽기·증가·저장을 Redis 내부 명령 하나로 끝낸다.

```text
초기 값: 0

Task A: INCR → Redis 내부에서 0 → 1, 결과 1 반환
Task B: INCR → Redis 내부에서 1 → 2, 결과 2 반환
```

```text
INCR의 원자성
= Lock을 직접 잡아서 구현하는 것이 아님
= Redis가 INCR 명령 함수 전체를 직렬로 실행
= 읽기·증가·저장 사이에 다른 명령이 끼지 못함
```

다만 원자성 범위는 Redis Instance 하나에서 실행되는 명령 하나다. Redis 장애 뒤 데이터가 반드시 남는 것, 다른 Redis Instance의 Key까지 함께 바뀌는 것, 여러 명령이 자동으로 묶이는 것을 뜻하지는 않는다.

## 5. Key·TTL·`INCR`으로 요청 제한을 만드는 방식

V2의 챗봇 요청 제한은 사용자별 카운터를 Redis String Key로 둔다.

```text
Key:   rate:chat:user:42
Value: 8
TTL:   20초
```

| 구성 | 의미 |
| --- | --- |
| Key | 무엇을 세는지 나타내는 이름. `rate:chat:user:42`는 42번 사용자의 챗봇 요청 수다. |
| `INCR` | 같은 Key의 숫자를 원자적으로 1 증가한다. |
| TTL | Key가 남아 있을 시간이다. 만료되면 Redis가 Key를 자동 삭제한다. |

예를 들어 “사용자별 60초에 10회” 정책이라면:

```text
1~10번째 INCR 결과 → 요청 허용
11번째 INCR 결과  → HTTP 429 Too Many Requests
60초 TTL 만료      → Key 삭제, 다음 요청은 다시 1회부터 계산
```

### TTL도 함께 원자적으로 설정해야 하는 이유

다음 구현은 위험하다.

```text
1. INCR rate:chat:user:42
2. 첫 요청이면 EXPIRE rate:chat:user:42 60
```

`INCR` 성공 뒤 `EXPIRE` 전에 Backend가 종료되면 TTL 없는 Key가 남을 수 있다. 그러면 카운터가 자동 초기화되지 않는다.

```text
INCR 성공 → 값 1
Backend 장애 → EXPIRE 미실행
→ TTL 없는 Key가 계속 남음
```

따라서 Backend는 Lua Script나 Redis Transaction으로 “증가 후 첫 요청이면 TTL 설정”을 Redis 내부의 하나의 원자적 작업으로 묶는다.

```lua
local count = redis.call('INCR', KEYS[1])
if count == 1 then
  redis.call('EXPIRE', KEYS[1], ARGV[1])
end
return count
```

Lua Script 실행 중에는 다른 Redis 명령이 중간에 끼어들지 않는다. 대신 긴 Script는 다른 요청을 모두 기다리게 할 수 있으므로, Rate Limit Script처럼 짧은 작업만 둔다.

## 6. Pub/Sub은 저장소가 아니라 실시간 방송이다

Pub/Sub은 현재 구독 중인 Client에게 메시지를 즉시 전달하는 방식이다.

```text
Task A: SUBSCRIBE sse-events
Task B: SUBSCRIBE sse-events
Task C: PUBLISH sse-events {"recipientUserId":42,"eventType":"notification"}

→ Task A·Task B가 그 순간 메시지 수신
→ 메시지는 Redis Key로 저장되지 않음
```

| 개념 | 의미 |
| --- | --- |
| Channel | 방송 주제 이름. 예: `sse-events` |
| Subscribe | Task가 해당 Channel의 메시지를 계속 수신하도록 연결 |
| Publish | Backend가 Channel에 메시지를 발행 |
| Subscriber | Channel을 구독해 메시지를 받는 Task |

V2의 각 API Backend Task는 `sse-events` Channel을 구독한다. 어떤 Task가 알림·챗봇 답변을 MySQL에 저장한 뒤 이벤트를 발행하면, 모든 Task가 이를 받고 자기 메모리에 해당 사용자의 SSE 연결이 있을 때만 실제 사용자에게 전송한다.

```text
Task B: MySQL에 답변 저장
→ PUBLISH sse-events { recipientUserId: 42, messageId: 805 }
→ 모든 Task가 수신
→ Task A만 userId 42의 SSE 연결을 찾아 전송
```

같은 사용자가 PC·모바일에서 접속해 연결이 Task A·B에 나뉘어 있어도, 두 Task가 모두 이벤트를 보내므로 각 기기 화면이 즉시 갱신된다.

### Pub/Sub 메시지가 사라져도 데이터가 사라지지 않는 이유

Pub/Sub은 구독자가 없거나 Redis가 장애이면 메시지를 보관하지 않는다. 하지만 V2에서는 Pub/Sub 발행 전에 답변·알림 원본을 MySQL에 저장한다.

```text
Redis Pub/Sub 이벤트를 놓침
≠ MySQL의 알림·대화 데이터 유실

사용자 재연결 또는 화면 재진입
→ MySQL API 조회
→ 최신 알림·대화 기록으로 화면 보정
```

## 7. Pub/Sub과 Redis Streams의 차이

| 구분 | Pub/Sub | Redis Streams |
| --- | --- | --- |
| 메시지 보관 | 하지 않음 | Stream에 남김 |
| Consumer가 꺼져 있을 때 | 메시지를 놓침 | 나중에 읽을 수 있음 |
| ACK·재시도 | 없음 | Consumer Group·Pending·ACK 지원 |
| 적합한 흐름 | 즉시 UI 알림 | 반드시 처리해야 할 Worker 작업 |
| V2 역할 | SSE 이벤트 전달 | 문서 처리 Queue 후보 |

SSE 이벤트는 MySQL 재조회로 누락을 보완할 수 있으므로 Pub/Sub을 사용한다. 문서 파싱처럼 반드시 처리·재시도해야 할 작업은 Stream 또는 SQS·RabbitMQ 같은 Queue를 별도로 비교한다.

## 8. Redis 장애와 영속성의 범위

### Redis가 멈춰도 사라지면 안 되는 것은 무엇인가

Redis는 V2에서 민원·대화·알림의 원본을 보관하지 않는다. 원본은 먼저 MySQL에 저장한다. 따라서 Redis 장애의 목표는 “모든 Redis 값을 되살리는 것”보다, **Backend가 빠르게 Redis에 다시 연결하고 즉시 전달 기능을 회복하는 것**이다.

```text
MySQL
→ 민원·대화·알림 원본 보존

Redis
→ 요청 제한 카운터와 실시간 전달 신호
```

### Redis 장애가 사용자 흐름에 미치는 영향

| Redis에서 맡은 역할 | Redis 장애 시 | 원본 데이터 영향 | 복구 뒤 동작 |
| --- | --- | --- | --- |
| Rate Limit Key·TTL | 사용자별 요청 횟수를 일시적으로 계산하지 못한다. | 없음 | Redis가 복구되면 새 요청부터 카운트를 다시 만든다. 장애 중 요청을 허용할지 차단할지는 별도 정책으로 정한다. |
| Pub/Sub | 새 알림·챗봇 답변의 즉시 SSE 전달이 잠시 멈춘다. | MySQL에 이미 저장했으므로 없음 | Redis Client가 다시 연결하고 모든 Task가 Channel을 다시 구독한 뒤, 새 이벤트부터 즉시 전달한다. |
| SSE 연결 | Redis 장애만으로 기존 SSE 연결이 반드시 끊기는 것은 아니다. | 없음 | 연결 자체는 해당 Task 메모리에 계속 남을 수 있다. Task가 종료되면 EventSource가 새 연결을 만든다. |

```text
알림·답변 MySQL 저장 성공
→ Redis 장애로 PUBLISH 실패
→ 사용자는 즉시 이벤트를 못 받을 수 있음
→ 알림·대화 API 조회로 MySQL 원본을 확인할 수 있음
```

### 놓친 즉시 이벤트는 어떻게 보완하는가

Redis Pub/Sub은 복구 뒤 과거 이벤트를 다시 보내지 않는다. 또한 Redis만 잠깐 장애인 경우에는 SSE 연결이 계속 열려 Frontend의 자동 재연결이 발생하지 않을 수도 있다.

따라서 누락 보완은 SSE 재연결만 믿지 않고, Frontend·Backend가 다음 중 필요한 흐름을 별도로 설계해야 한다.

- 앱 진입·알림함 진입·화면 포커스 시 최신 알림 조회
- 챗봇 요청 뒤 예상 시간 안에 답변 SSE가 오지 않으면 대화방 메시지 조회
- 필요 시 Redis 복구 뒤 현재 연결 사용자에게 화면 갱신 신호 전송

이 조회는 MySQL을 기준으로 수행하므로, Redis가 전달하지 못한 이벤트도 화면에 반영할 수 있다.

### RDB·AOF·Replica는 무엇을 보완하는가

| 기능 | 하는 일 | V2 Redis 역할에서의 의미 |
| --- | --- | --- |
| RDB Snapshot | 특정 시점의 Redis 전체 상태를 파일로 저장한다. | 마지막 Snapshot 뒤의 짧은 Rate Limit 값은 복구하지 못할 수 있다. |
| AOF | `SET`, `INCR` 같은 변경 명령을 순서대로 기록해 재시작 때 재생한다. | 더 최근의 Key 상태 복구에는 도움이 되지만, Pub/Sub 방송을 재생하지는 않는다. |
| Replica | 다른 Redis Node에 데이터를 복제해 Primary 장애 뒤 전환 후보로 둔다. | Redis 중단 시간을 줄일 수 있지만, MySQL 원본 보호를 대신하지는 않는다. |

V2의 Rate Limit Key는 짧은 TTL 뒤 원래 삭제될 값이고, Pub/Sub 메시지는 원래 보관하지 않는 방송이다. 따라서 RDB·AOF는 Redis 상태 복구에 도움을 줄 수는 있어도, V2의 데이터 정합성을 보장하는 핵심 수단은 아니다.

```text
Redis 장애 대응의 우선순위

1. Backend가 Redis에 재연결하고 Channel을 다시 구독한다.
2. 놓친 알림·답변은 MySQL API 조회로 보완한다.
```

## 9. V2에 적용할 Redis 사용 원칙

```text
1. MySQL 저장 성공 뒤에만 Pub/Sub 이벤트를 발행한다.
2. SSE 연결은 Redis가 아니라 각 API Backend Task 메모리에 유지한다.
3. 모든 Task는 같은 Channel을 구독하고, 자기 연결만 사용자에게 전송한다.
4. Rate Limit은 Redis String Key·TTL·원자적 증가로 처리한다.
5. Redis는 영구 원본을 보관하지 않는다.
6. Pub/Sub과 Rate Limit Key는 이름 공간을 분리한다.
```

```text
Rate Limit Key:  rate:chat:user:{userId}
Pub/Sub Channel: sse-events
```
