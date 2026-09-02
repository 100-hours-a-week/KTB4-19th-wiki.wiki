## ER 다이어그램
[alt](url)
[ERDCloud](https://www.erdcloud.com/d/wTuouLBimEmBRJwdJ)

## 테이블 정의서

### users


### user_agreements


### user_notifications (사용자 수신 알림)
#### 테이블 설명
사용자별 알림 수신 내역 및 개별 읽음/삭제 상태를 관리하는 매핑(연결) 테이블입니다.

#### 설계 근거 및 구조 변경 이유
* **다대다(N:M) 관계 처리 및 DB 용량 획기적 절감:**
  * 기존 단일 테이블 구조에서는 "엘리베이터 점검 안내" 같은 공지를 1,000명의 입주민에게 전송할 때 똑같은 알림 내용을 DB에 1,000번 반복해서 `INSERT`해야 했습니다.
  * 연결 테이블을 둠으로써 알림 원본(`Notifications`)은 1개만 생성하고, 수신자 매핑 정보만 1,000건 저장하여 DB 용량 과다 점유 및 중복 작성을 방지했습니다.
* **사용자별 수신/확인 상태의 독립적 관리 (필드 이전):**
  * 동일한 알림이라도 사용자마다 읽음 상태, 읽은 시각, 삭제 여부가 각각 다르게 처리되어야 합니다.
  * 따라서 기존 `Notifications` 테이블에 존재하던 **읽음 여부(`is_read`), 읽은 시각(`read_at`), 삭제 여부(`deleted_at`)** 필드를 `User_notifications` 연결 테이블로 이전하여 개별 사용자의 독립적인 상태 업데이트를 보장하도록 설계했습니다.

#### 컬럼 목록
#### 컬럼 목록
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;논리명&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | 물리명 | 데이터 타입 | NULL 허용 | 기본값 | 제약조건 | 설명 |
| :--- | :--- | :--- | :---: | :--- | :--- | :--- |
| 수신알림 ID | user_noti_id | BIGINT | N | AUTO_INCREMENT | PRIMARY KEY | 사용자 수신 알림 식별자 |
| 사용자 ID | user_id | BIGINT | N | - | FOREIGN KEY | 알림을 받은 사용자 식별자 (Users.user_id 참조) |
| 알림 원본 ID | noti_id | BIGINT | N | - | FOREIGN KEY | 연결된 알림 원본 식별자 (Notifications.noti_id 참조) |
| 읽음 여부 | is_read | BOOLEAN | N | FALSE | - | 사용자별 알림 읽음 상태 (TRUE / FALSE) |
| 읽은 시각 | read_at | DATETIME | Y | NULL | - | 사용자가 알림을 확인한 시각 |
| 생성일 | created_at | DATETIME | N | CURRENT_TIMESTAMP | - | 수신 알림 생성 시각 |
| 수정일 | updated_at | DATETIME | N | CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP | - | 최종 수정 시각 |
| 삭제일 | deleted_at | DATETIME | Y | NULL | - | 사용자별 알림 삭제 시각 |

#### 인덱스 (Index)
* `idx_user_read_created` : `(user_id, is_read, created_at DESC)` - 사용자별 미확인 알림 조회 및 최근 수신 알림 목록 정렬 조회 최적화


### notifications


### buildings


### rooms


### invitation_codes


### rule_documents


### conversations


### messages


### message_attachments


### complaints


### complaint_details


### complaint_groups


### insights

