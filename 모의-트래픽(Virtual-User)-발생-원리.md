# Virtual User(모의 트래픽) 발생 원리
저희 모의 트래픽은 queue-backend에서 가상 유저를 “대기열에 주입”하고, 대기열 처리(Lua) 과정에서 가상 유저만 “작업 큐로 분리”한 뒤, ticket-server의 VirtualUserWorker가 이를 소비하며 실제 예매 로직(ReservationService.reserve)을 호출하는 방식으로 동작합니다.

## 1) 가상 유저 “생성” (대기열 주입)

가상 유저는 `queue-backend`에서 생성됩니다. (`VirtualUserInjector`)

- **트리거**: 첫 실유저가 대기열에 들어올 때 (`QueueService.createEntry()`에서 `ensureVirtualInjectionStarted()` 호출)
- **중복 방지**: `queue:started:ticketing` 락 키를 Redis에 `NX`로 잡아 **1회만 주입 프로세스가 시작**되게 합니다(24시간 TTL).
- **유저 ID 형식**: `V_` prefix를 가진 랜덤 ID (`V_` + 실제 유저의 base64url형태 userId)

주입 방식은 “한 번에 목표치까지 꽂는” 게 아니라, **burst 기간 동안 점진적으로 목표치에 도달**하도록 설계했습니다.

- 시작 시점: `initial_jump_ratio` 만큼은 즉시 주입 (예: 목표 100, ratio 0.3 → 30명 즉시)
- 이후: `tick_interval_ms`마다 현재 경과 시간에 맞는 목표치(`targetAtMoment`)를 계산하고, 부족분을 배치 단위로 추가
- 종료 조건:
  - 누적 주입 수가 `target_total`에 도달
  - 대기열이 `target_total`에 도달(포화)
  - 티켓팅이 닫힘(open=false)


## 2) 가상 유저 “승격” (대기열 → 활성 큐, 그리고 가상 작업 큐 분리)

대기열에서 활성 큐로 옮기는 작업은 `queue-backend`의 `QueueWorker`가 수행하며, 핵심 로직은 Lua(`sync-and-promote-waiters.lua`)로 원자적으로 처리합니다.

- 일정 주기(`worker.transfer_interval_sec`)마다:
  - 만료된 active 정리
  - (heartbeat 사용 시) heartbeat 끊긴 waiting 유저 정리
  - 빈 자리(`max_capacity - active_count`)만큼 waiting에서 오래된 순으로 승격

여기서 **가상 유저 판별**이 들어갑니다.

- 실유저: `HEARTBEAT_QUEUE`에 score가 존재(하트비트 갱신함)
- 가상유저: 하트비트가 없으므로 score가 없음 → `VIRTUAL`

가상 유저로 판별되면, active로 승격시키는 것과 동시에 **`VIRTUAL_ACTIVE_QUEUE`**(List)에 `LPUSH`하여 “가상 유저 작업 큐”로도 전달합니다. 즉,

- 실유저: waiting → active
- 가상유저: waiting → active **+** `VIRTUAL_ACTIVE_QUEUE`로 작업 전달


## 3) ticket-server에서 “봇 행동” 실행 (예매 시도 + 취소표 생성)

`ticket-server`에는 `VirtualUserWorker`가 상시 돌아가며, `VIRTUAL_ACTIVE_QUEUE`에서 작업을 소비합니다.

- **대기**: `BRPOP(VIRTUAL_ACTIVE_QUEUE, timeout)`으로 가상 유저 ID를 가져옴
- **설정 동기화**: Redis 동적 설정(`config:queue`, `config:ticket`)을 주기적으로 refresh하여 런타임 튜닝 가능
- **사람처럼 보이기**: `thinking_time_ms`에 랜덤 지터(0.75~1.25)를 곱해 “망설임”을 흉내

예매 동작은 아래 순서입니다.

1. `CURRENT_TICKETING_SESSIONS`에서 sessionId를 랜덤 선택
2. `session:{sessionId}:blocks`에서 blockId 랜덤 선택
3. `block:{blockId}`의 `{rowSize,colSize}`를 읽고, 좌석 좌표를 랜덤으로 뽑음
4. `ReservationService.reserve(..., userId, isVirtual=true)` 호출
   - 티켓팅이 닫혀 있으면(`TICKETING_OPEN !== true`) 즉시 중단
   - 좌석 충돌 등 4xx는 정해진 횟수(`max_seat_attempts`)만큼 재시도
   - 성공하면 **(확률적으로) 취소를 수행**해 취소표를 만듦
     - `cancel_ratio` 확률로 5~10초 후 해당 좌석 key들을 `DEL`하여 좌석을 다시 비움


## 4) 완료 이벤트로 “회전” (활성 슬롯 회수 → 다음 유저 승격 가속)

예매가 끝나면(성공이든, 가상 유저가 조기 종료하든) `QUEUE_EVENT_DONE` 채널로 PubSub 메시지가 발행됩니다.

- `queue-backend`의 `QueueTrigger`가 `QUEUE_EVENT_DONE`을 구독
- 메시지를 받으면:
  - 해당 유저를 `ACTIVE_QUEUE`에서 제거하고(`removeActiveUser`)
  - 즉시 한 번 더 승격 로직을 실행(`processQueueTransfer`)
- PubSub 페이로드는 JSON이든 평문이든 처리하며, **`userId`가 `V_`로 시작하면 isVirtual로 판별**합니다.

이 구조 덕분에 활성 큐의 빈 자리가 생기면 곧바로 다음 유저가 들어오고, 가상 유저도 동일하게 회전하며 **지속적인 트래픽**이 형성됩니다.


## 런타임 설정

가상 트래픽의 “양(큐 주입)”과 “행동(예매/취소)”은 Redis 동적 설정으로 조절합니다.

- **`config:queue` (주입/큐 처리)**
  - `virtual.enabled`, `virtual.target_total`, `virtual.burst_duration_sec`, `virtual.inject_batch_size`, `virtual.tick_interval_ms` …
  - `worker.max_capacity`, `worker.transfer_interval_sec` …

- **`config:ticket` (가상 유저 행동)**
  - `virtual.thinking_time_ms`, `virtual.process_delay_ms`, `virtual.max_seat_attempts`, `virtual.cancel_ratio`, `virtual.brpop_timeout_sec` …

## 한 사이클 요약

- **가상 유저 생성**: `queue-backend`가 `V_...` 유저를 waiting queue에 점진 주입
- **가상 유저 승격/분리**: Lua가 waiting→active 승격 시, 가상 유저만 `VIRTUAL_ACTIVE_QUEUE`로도 푸시
- **가상 유저 예매**: `ticket-server`의 `VirtualUserWorker`가 BRPOP으로 받아 실제 예매 로직을 호출(랜덤 좌석/재시도/취소표)
- **회전**: 완료 이벤트(`QUEUE_EVENT_DONE`)로 active 슬롯을 회수하고 즉시 다음 승격을 촉진하여 트래픽을 지속적으로 유지