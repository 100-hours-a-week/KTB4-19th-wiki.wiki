# V2 SSE 동작 방식과 설계

이 문서는 SSE(Server-Sent Events)가 HTTP 위에서 실제로 어떻게 동작하는지 학습하고, 그 이해를 바탕으로 집사이 V2의 SSE 연결·재연결·누락 보완 범위를 설계한 문서다.

## 1. SSE는 무엇인가

SSE는 브라우저가 HTTP 요청 하나를 열고, 서버가 그 응답을 끝내지 않은 채 이벤트를 계속 흘려보내는 **서버 → 브라우저 단방향 전송 규칙**이다.

```text
일반 HTTP
Browser ── 요청 ──> Server
Browser <── 응답 ── Server     ← 응답이 끝나면 요청도 끝남

SSE
Browser ── GET /events ──> Server
Browser <── 열린 HTTP 응답 ── Server
Browser <── event 1 ───────── Server
Browser <── event 2 ───────── Server
                              ← 서버가 응답을 닫기 전까지 유지
```

SSE가 별도의 서버나 별도 TCP 프로토콜을 만드는 것은 아니다. Backend가 `text/event-stream` 형식의 HTTP 응답을 열어 두고 데이터를 쓰는 방식이다.

### Socket·HTTP·SSE·WebSocket의 관계

| 계층 또는 방식 | 역할 | 집사이 V2에서의 위치 |
| --- | --- | --- |
| TCP Socket | 네트워크에서 두 프로그램이 데이터를 주고받는 연결 통로 | 브라우저↔ALB, ALB↔Backend의 기반 |
| HTTP | 요청·응답 규칙 | 민원 등록·챗봇 질문·조회 API |
| SSE | HTTP 응답을 열어 두고 서버 이벤트를 보내는 규칙 | 알림·완성된 챗봇 답변 |
| WebSocket | HTTP Handshake 뒤 양방향 메시지를 주고받는 규칙 | 현재는 사용하지 않음 |

ALB는 클라이언트와 Target 사이에 각각 별도 연결을 유지한다. 따라서 브라우저에서 Backend까지 Socket 하나가 그대로 이어지는 구조로 이해하면 안 된다.

```text
Frontend ── [front-end TCP connection] ── ALB ── [back-end TCP connection] ── Fargate Task
```

## 2. 왜 SSE를 쓰는가

집사이 사용자는 서버가 새 정보를 알려 주기를 원하지만, 서버와 사용자가 같은 연결에서 서로 계속 메시지를 주고받을 필요는 없다.

| 사용자 흐름 | 방향 | V2 방식 |
| --- | --- | --- |
| 챗봇 질문·민원 접수 | 사용자 → 서버 | 기존 HTTP API |
| 민원 상태 변경·관리자 답변 알림 | 서버 → 사용자 | SSE |
| AI 답변 완료 | 서버 → 사용자 | SSE |

현재 V2는 공동 편집, 실시간 게임, 토큰 단위 AI 응답처럼 사용자가 같은 연결에서 계속 메시지를 보내야 하는 요구가 없다. 따라서 WebSocket보다 SSE가 현재 요구에 맞고, 연결·재연결 모델도 단순하다.

> **V2 SSE 설계 결정**
>
> 알림과 완성된 챗봇 답변은 SSE로 전달한다. 챗봇 메시지와 민원 관련 쓰기 요청은 기존 HTTP API로 보낸다. AI 답변은 토큰 단위로 스트리밍하지 않고, 완성된 답변을 저장한 뒤 이벤트 하나로 알린다.

## 3. 연결은 어떻게 열리고 유지되는가

Frontend는 브라우저의 `EventSource` API로 이벤트 URL을 요청한다.

```javascript
const source = new EventSource('/api/events');

source.addEventListener('notification', handleNotification);
source.addEventListener('chat-complete', handleChatComplete);
source.onerror = handleSseError;
```

Backend는 성공 상태와 SSE MIME Type을 응답한 뒤, 응답 본문을 닫지 않는다.

```http
GET /api/events HTTP/1.1
Accept: text/event-stream

HTTP/1.1 200 OK
Content-Type: text/event-stream; charset=utf-8
Cache-Control: no-cache
Connection: keep-alive

... 이후에도 응답 본문을 계속 전송 ...
```

```mermaid
sequenceDiagram
    participant F as Frontend EventSource
    participant A as ALB
    participant T as API Backend Task

    F->>A: GET /api/events
    A->>T: GET /api/events
    T-->>A: 200, Content-Type: text/event-stream
    A-->>F: 열린 HTTP 응답
    Note over F,T: Task가 연결 정보를 메모리에 보관
    T-->>F: SSE 이벤트를 필요할 때 전송
```

### Backend가 연결마다 보관하는 것

Backend는 일반적으로 다음처럼 현재 Task에 연결된 사용자의 응답 객체 또는 Emitter를 메모리에 둔다.

```text
Task A 메모리

userId 17 → SSE 연결 1개
userId 42 → SSE 연결 1개
userId 91 → SSE 연결 2개 (PC·모바일 동시 접속)
```

이 값은 MySQL에 영구 저장하는 데이터가 아니다. Task가 재시작되거나 연결이 끊기면 사라진다. 따라서 SSE 연결 정보 자체를 데이터 원본으로 취급하면 안 된다.

## 4. 이벤트는 어떤 형식으로 전달되는가

SSE 본문은 `text/event-stream`이라는 줄 단위 형식을 사용한다. 빈 줄 하나가 이벤트 하나의 끝이다.

```text
event: notification
data: {"notificationId":482,"complaintId":42,"status":"RESOLVED"}

event: chat-complete
data: {"conversationId":91,"messageId":805,"content":"답변이 완료되었습니다."}

```

| 필드 | 브라우저에서의 의미 | V2 활용 방향 |
| --- | --- | --- |
| `data` | 이벤트 본문. 여러 줄이면 줄바꿈으로 합쳐 전달한다. | 화면 갱신에 필요한 ID와 최소 정보 |
| `event` | 이벤트 이름. 생략하면 기본 `message` 이벤트다. | `notification`, `chat-complete` 등으로 구분 |
| `id` | 마지막으로 처리한 이벤트 식별자 | 정밀 재전송이 필요할 때 검토 |
| `retry` | 재연결 전 대기 시간(ms) | 필요할 때 Backend가 안내 |
| `:`로 시작하는 줄 | 브라우저가 무시하는 주석 | Heartbeat |

Heartbeat는 화면을 갱신하지 않는 작은 데이터다.

```text
: heartbeat

```

Backend는 `data`에 민원·대화 전문이나 다른 사용자 정보를 과도하게 넣지 않는다. 이벤트는 “새 데이터가 생겼다”는 신호와 식별자 역할을 우선하고, 필요하면 권한이 확인된 API 조회로 상세 데이터를 가져온다.

## 5. Heartbeat와 재연결

연결은 영구적이지 않다. 모바일 네트워크 전환, 브라우저 백그라운드 처리, 배포 중 Task 교체, 네트워크 장애, 중간 장비의 유휴 제한으로 언제든 끊길 수 있다.

| 항목 | 해결하려는 문제 | 동작 주체 |
| --- | --- | --- |
| Heartbeat | 오랫동안 이벤트가 없을 때 중간 장비가 유휴 연결이라고 판단해 끊는 일을 줄인다. | Backend |
| 재연결 | 이미 끊어진 SSE 연결을 새로 연다. | Browser `EventSource` |

둘은 대체 관계가 아니다. Heartbeat는 **끊김을 줄이는 장치**이고, 재연결은 **끊어진 뒤의 복구 동작**이다.

```text
정상 연결
→ Heartbeat가 주기적으로 전송됨
→ 그래도 Task 교체·네트워크 장애 등으로 연결이 끊길 수 있음
→ EventSource가 재연결 요청 생성
→ ALB가 정상 Task 중 하나에 새 연결을 전달
```

ALB는 Frontend 대신 재연결하지 않는다. 브라우저가 새 `GET /api/events` 요청을 만들고, ALB는 그 요청을 정상 Target으로 라우팅한다. 새 연결은 기존 Task가 아니라 다른 Task에 열릴 수 있다.

### V2에서 확인할 연결 설정

| 항목 | 설계 방향 | 이유 |
| --- | --- | --- |
| ALB idle timeout | Heartbeat 주기보다 충분히 길게 설정 | 이벤트가 없더라도 유휴 시간만으로 연결이 끊기지 않게 한다. |
| Backend Async timeout | SSE 연결을 일반 API 응답처럼 짧게 종료하지 않도록 설정 | Backend가 먼저 SSE 응답을 닫지 않게 한다. |
| 배포·Task 종료 | 새 연결을 막고 기존 연결을 정리할 시간을 둔다 | 사용자가 EventSource 재연결을 통해 정상 Task로 이동하게 한다. |
| 관측 | 활성 연결 수, 끊김·재연결 수, 전송 오류를 확인 | Task별 연결 편중과 설정 오류를 찾는다. |

ALB의 기본 idle timeout은 60초이므로, 실제 Heartbeat 주기와 ALB 속성은 배포 전에 함께 확정해야 한다. 연결 유지 시간과 Backend 리소스 사용량의 균형도 부하 테스트로 확인한다.

### 예상 SSE 연결 수와 실행 환경 검증

SSE는 연결을 한 번 열어 둔 뒤 서버 이벤트가 발생할 때만 데이터를 전송한다. 따라서 짧은 주기로 HTTP 요청을 반복하는 Polling보다 불필요한 요청 생성과 모바일 네트워크·전력 사용을 줄일 수 있고, 브라우저 `EventSource`는 연결 단절 뒤 재연결도 시도한다.

다만 연결이 유지되는 동안 ALB와 API Backend는 TCP 연결·Backend 메모리·파일 디스크립터를 계속 사용한다. 연결당 자원 사용량은 Spring SSE 구현과 Task 사양, Heartbeat 주기, 연결 정리 방식에 따라 달라지므로, “SSE는 가볍다”는 일반적 특성만으로 현재 실행 환경이 충분하다고 확정하지 않는다.

| 검증 상황 | 연결 수 가정 | Task 2개 균등 분산 시 |
| --- | ---: | ---: |
| 평상시 | 평균 DAU 10,300명의 10% → 약 1,030개 | Task당 약 515개 |
| 지역 단위 단기 피크 | 평상시 연결 + 영향 사용자 약 1,269개 → 약 2,300개 | Task당 약 1,150개 |

단기 피크 값은 영향 사용자가 서비스를 이용하는 동안 연결을 유지한다고 본 **보수적 초기 검증 상한**이다. 한 사용자가 PC·모바일 또는 여러 탭에서 동시에 접속하면 SSE 연결 수는 사용자 수보다 늘어날 수 있다.

실제 SSE 구현 뒤에는 약 2,300개 연결을 유지한 상태에서 다음을 검증한다.

- Task별 CPU·Memory·파일 디스크립터 사용량
- Heartbeat 전송 지연, 끊김 및 재연결 성공률
- SSE 연결이 일반 API의 P95 지연에 미치는 영향
- ALB·Nginx idle timeout과 브라우저 ↔ Nginx 구간의 HTTP/2 협상 상태

현재 Nginx 환경에서는 브라우저 요청이 HTTP/1.1로 확인되었다. HTTP/1.1은 같은 Origin에서 브라우저가 동시에 유지할 수 있는 연결 수가 제한되므로 탭마다 `EventSource`를 중복 생성하지 않고, 화면 이탈·로그아웃 때 `close()`로 정리한다. 실제 ALB 배포 전에는 HTTPS 구간의 HTTP/2 활성화 여부와 실제 협상 결과를 함께 확인한다.

## 6. 전달 보장: SSE가 해 주는 것과 하지 않는 것

SSE는 **현재 열려 있는 연결로 이벤트 바이트를 보내는 통로**다. 다음을 자동 보장하지 않는다.

| 상황 | SSE만으로 보장되지 않는 것 |
| --- | --- |
| 전송 직후 연결 단절 | 사용자가 이벤트를 실제로 화면에 반영했는지 |
| 사용자가 오프라인 | 나중에 반드시 그 이벤트를 받는지 |
| Task 재시작 | Task 메모리에 있던 연결과 미전송 이벤트 유지 |
| 같은 이벤트 재전송 | Frontend가 중복 없이 처리하는지 |

따라서 집사이는 **MySQL을 원본 기록**, **SSE를 즉시 알림 신호**로 나눈다.

```text
1. Backend가 알림·AI 답변을 MySQL에 저장
2. 저장이 성공한 뒤 SSE 이벤트를 보냄
3. 사용자 화면은 즉시 갱신
4. SSE를 놓쳤다면 재연결 뒤 API 조회로 MySQL 원본과 다시 맞춤
```

### 재연결 뒤 화면 동기화

“화면 동기화”는 과거 알림을 모두 SSE로 다시 푸시한다는 뜻이 아니다. 화면마다 필요한 범위만 API로 조회한다.

| 화면 | 조회 기준 예시 |
| --- | --- |
| 알림함·뱃지 | 현재 사용자 + 읽지 않은 알림 또는 마지막 조회 뒤 생성된 알림 |
| 챗봇 대화방 | `conversation_id` + 마지막으로 보유한 `message_id` 이후 메시지 |

Frontend는 `notificationId`, `messageId`처럼 원본 데이터의 식별자를 기준으로 이미 화면에 반영한 이벤트인지 판단한다. 같은 이벤트가 두 번 도착해도 중복 표시하지 않도록 하는 역할은 Frontend·Backend 데이터 모델에 있다.

### `id`와 `Last-Event-ID`

SSE 이벤트에 `id`를 포함하면 브라우저는 마지막으로 받은 ID를 기억하고, 재연결 요청에 `Last-Event-ID` 헤더를 보낼 수 있다. Backend가 이벤트 로그를 보관한다면 그 ID 이후 이벤트만 다시 보낼 수 있다.

```text
id: 805
event: chat-complete
data: {"messageId":805}

연결 끊김 → 재연결 요청 헤더: Last-Event-ID: 805
```

현재 V2는 MySQL 알림·대화 조회로 누락을 보완한다. 그래서 이벤트 ID 기반 정밀 재전송은 초기 필수 요구사항이 아니다. 재조회 비용이 커지거나 엄격한 이벤트 순서 보장이 필요해질 때 별도로 설계한다.

## 7. 집사이 챗봇·알림 SSE 설계

### 챗봇 답변

외부 AI 호출은 최대 5초 안에 답변이 온다는 가정이다. 이 대기 시간에는 MySQL Connection이나 Transaction을 유지하지 않는다.

```mermaid
sequenceDiagram
    participant U as 사용자
    participant T as API Backend Task
    participant AI as 외부 AI 서버
    participant DB as MySQL
    participant C as SSE 연결 보유 Task

    U->>T: 챗봇 질문 HTTP 요청
    T->>DB: 사용자 메시지 저장
    T->>AI: 답변 요청
    Note over T,AI: DB Connection·Transaction 미보유
    AI-->>T: 완성된 답변
    T->>DB: AI 답변 저장
    T-->>C: 별도 Task 간 전달 경로로 새 답변 신호 전달 필요
    C-->>U: chat-complete 이벤트
```

답변을 MySQL에 먼저 저장하는 이유는 SSE 전송 뒤 연결이 끊겨도 대화방 재조회로 답변을 복구할 수 있게 하기 위해서다.

### 민원·알림

민원 상태 변경이나 관리자 답변도 같은 순서를 따른다.

```text
민원 상태 변경 Transaction 성공
→ 사용자 알림 기록 저장
→ 해당 사용자의 SSE 연결로 notification 이벤트 전송
→ 연결이 없거나 전송 실패하면 알림함 API 조회에서 보완
```

SSE 이벤트를 받는 사용자는 로그인한 사용자 전체가 될 수 있지만, Backend는 연결마다 인증된 `user_id`와 권한 범위를 확인한다. 한 건물의 알림이 다른 건물 사용자에게 전송되어서는 안 된다.

## 8. 다중 Task 환경에서 SSE 설계가 남기는 문제

SSE 연결은 연결을 받은 Task의 메모리에만 있다. ALB가 요청을 분산하므로, 이벤트를 생성한 Task와 사용자 연결을 보유한 Task가 달라질 수 있다.

```text
사용자 SSE 연결 → Task A 메모리
챗봇 요청 처리  → Task B
AI 답변 생성    → Task B

Task B는 Task A의 SSE 연결 객체를 직접 쓸 수 없다.
```

Task B가 Task A에게 이벤트 사실을 알리는 것은 가능하다. 다만 연결 위치를 찾고, Task 교체·장애 뒤에도 전달하기 위한 **공용 Task 간 이벤트 경로**가 필요하다. 이 요구사항을 해결하기 위해 다음 단계에서 Redis Pub/Sub, 직접 호출, Polling, 별도 Broker를 비교한다.
