# 현재 설계.

## 1. RDB (MySQL)

공연의 메타데이터 및 공연장 정보를 관리한다.

### ERD 그래프

<aside>
💡

논리적인 관계만 표기하였다. EERD(물리적인 설계) 와 확실하게 구분.

</aside>

- 참고 사이트.
    
    https://www.conceptdraw.com/examples/what-is-chen-notation
    
    https://www.relationaldbdesign.com/database-design/module7/idef1x-crowsfoot-chen-model.php
    
    https://hudi.blog/entity-relation-diagram/
    
    https://excalidraw.com/#room=8911369dc38185912c7d,1I4e9KZmOIdP45MsggqKig
    

<img width="408" height="474" alt="image" src="https://github.com/user-attachments/assets/450750c7-f70a-4423-b739-653f3c301c7c" />

crow’s foot 방식

<img width="463" height="576" alt="image" src="https://github.com/user-attachments/assets/3dc224d4-ec31-4fcf-9f66-297ef57ea5a9" />

chen 방식

---

#### **Venues (공연장)**

- `id` (int, PK): 고유 식별자
- `venue_name` (varchar(50)): 공연장 이름
- `block_map_url` (varchar(500), Nullable): 공연장 좌석 배치도 SVG 이미지 경로

#### **Blocks (구역)**

- `id` (int, PK): 고유 식별자
- `venue_id` (int, FK): 소속 공연장 ID
- `block_data_name` (varchar(50)): SVG 파일 내 구역 식별자 (data-block-name)
- `row_size` (int): 구역의 가로 좌석 수
- `col_size` (int): 구역의 세로 좌석 수

#### **Performances (공연)**

- `id` (int, PK): 고유 식별자
- `performance_name` (varchar(100)): 공연 제목
- `ticketing_date` (datetime): 티켓팅 시작 일시
- `platform` (varchar(20)): 예매 플랫폼 (interpark, yes24, melon-ticket)

#### **Sessions (회차)**

- `id` (int, PK): 고유 식별자
- `performance_id` (int, FK): 소속 공연 ID
- `venue_id` (int, FK): 공연이 진행되는 공연장 ID
- `session_date` (datetime): 실제 공연 진행 일시

#### **Grades (좌석 등급)**

- `id` (int, PK): 고유 식별자
- `session_id` (int, FK): 해당 등급이 정의된 회차 ID
- `name` (varchar): 등급명 (VIP, R, S, A 등)
- `price` (int): 해당 등급의 가격

#### **Block_Grades (구역별 등급 매핑)**

- `id` (int, PK): 고유 식별자
- `session_id` (int, FK): 회차 ID
- `block_id` (int, FK): 구역 ID
- `grade_id` (int, FK): 등급 ID
- *특이사항*: 회차마다 특정 구역의 등급이 달라질 수 있으므로 회차(Session)별로 매핑함

---

## 2. Redis (Ticket Server)

실시간 좌석 예매 및 동시성 제어를 담당한다.

| Key 패턴 | Type | 설명 |
| --- | --- | --- |
| `reservation:session:{sid}:block:{bid}:row:{r}:col:{c}` | String | 특정 좌석의 점유 정보 (Value: `userId`) |
| `reservation:lock:user:{userId}` | String | 유저별 중복 요청 방지 락 (TTL: 5s) |
| `rank:session:{sid}` | String | 해당 회차의 예매 성공 순번 (Atomic Counter) |
| `session:{sid}:blocks` | Set | 회차에 포함된 유효 구역 ID 목록 |
| `block:{bid}` | String (JSON) | 구역의 크기 정보 (`rowSize`, `colSize`) |
| `is_ticketing_open` | String | 전체 티켓팅 오픈 여부 (true/false) |

---

## 3. Redis (Queue Server)

사용자 유입 제어 및 대기 순번을 관리한다.

| Key 패턴 | Type | 설명 |
| --- | --- | --- |
| `queue:waiting` | Sorted Set | 대기열 (Score: 진입 시간, Member: `userId`) |
| `queue:heartbeat` | Sorted Set | 하트비트 관리 (Score: 마지막 활동 시간, Member: `userId`) |
| `queue:active:user:{userId}` | String | 활성 상태 확인용 키 (존재 시 예매 가능) |

---

## 4. Pub/Sub (Redis)

서버 간 실시간 이벤트 전파를 위해 사용한다.

| 채널명 | 발행자 | 구독자 | 목적 |
| --- | --- | --- | --- |
| `queue:event:done` | Ticket Server | Queue Server | 예매 완료 유저 대기열 이탈 및 다음 대기자 활성화 |

---

# 설계 변경 과정.

> 왜 이런 구조가 나오게 되었는지를 설명한다.
> 

## 1차 설계.

<img width="577" height="173" alt="image" src="https://github.com/user-attachments/assets/e399586a-19b6-4b0a-bec5-1010bd8b0f73" />


가장 간단한 초창기 버전으로 공연장을 중심으로 공연과 구역이 나뉜다.

```json
고척돔(공연장)의 A-1 구역(구역)
고척돔(공연장)의 B-1 구역(구역)

고척돔(공연장)에서 열리는 아이유 전국투어(공연)
고척돔(공연장)에서 열리는 임영웅 콘서트(공연)
```

<aside>
💡

> 공연장과 공연이 N:M 관계가 아닌 이유.
하나의 공연이 동시에 여러 공연장에서 발생할 수가 없다.
아이유 전국투어가 동시에 고척돔과 장충 체육관에 열릴 수가 없다.
> 
</aside>

## 2차 설계.

<img width="510" height="277" alt="image" src="https://github.com/user-attachments/assets/aebad902-3ebc-4938-afc7-e36621f817f2" />

공연마다 등급이 존재할 수 있다. (R석, S석, VIP 석)
이 등급은 공연마다 별도로 존재한다.
(임영웅 콘서트의 R석과 아이유 콘서트의 R석은 다르다.)

<aside>
💡

구역과 등급이 N:M 관계인 이유.
같은 고척돔의 A-1 구역이라도 여러 등급이 올 수 있다. (아이유에서는 R등급, 임영웅에서는 S등급)
반대로 아이유 콘서트의 R등급에도 여러 좌석이 올 수 있다. (A-3 구역, A-4 구역이 R등급)
그래서 구역과 등급 N:M 관계이다.
물리적인 설계에서는 N:M 관계를 표현하기위해
1:N, N:1 관계를 매핑하는 별도의 테이블이 필요함.(BlockGrades)

</aside>

## 3차 설계.

<img width="509" height="439" alt="image" src="https://github.com/user-attachments/assets/cab01ff6-0156-4c2e-8247-2ed645c8a2db" />

공연에는 여러 회차가 존재할 수 있다.
아이유 전국 투어를 생각해보자.
1월 1일 고척돔 18시 공연.
1월 2일 장충 체육관 20시 공연.
1월 3일 인스파이어 아레나 19시 공연.
같은 하나의 아이유 전국 투어이지만 공연 회차(Session) 정보에 따라 여러개로 나뉠 수 있다.

그러면 실제 공연에 대한 정보는 회차가 갖게된다. (공연장과 좌석 등급 정보는 특정 회차마다 다르기에.)