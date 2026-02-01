먼저 간단한 티케팅 사이클 설명을 먼저 진행하겠습니다.

# 티켓팅 사이클.

저희의 티켓팅 시뮬레이션은 5분 주기로 반복됩니다.
1시 정각, 1시 5분, 1시 10분, 1시 15분에 티켓팅이 열리는 구조입니다.

<img width="484" height="343" alt="image" src="https://github.com/user-attachments/assets/3e4d355b-d016-4f16-a747-2c99e961bbdd" />

## setup 단계.

티켓팅 진행을 위해 Core Server에서 필요한 정보들을 받아와야합니다.

<img width="584" height="226" alt="image" src="https://github.com/user-attachments/assets/1fea2126-0367-487a-a497-177f79993baa" />

현재 시각을 기준으로 최신 공연을 검색합니다.

<img width="296" height="39" alt="image" src="https://github.com/user-attachments/assets/3bd02c10-e885-43d7-81c7-0c663e481d46" />

최신 공연의 공연장, 공연 구역, 크기 등을 가져와 Redis에 저장합니다.

## open 단계.

티켓팅이 open 되는 단계입니다.
이 단계에서는 단순히 `is_ticketing_open` 이라는 boolean값을 true로 변경할 뿐입니다.
이 상태값은 예매 요청을 받을지 말지를 결정합니다.

client 입장에서 예매를 진행할때는 이 flag가 true 되어있는지만 신경쓰면 됩니다.

## close 단계.

티켓팅이 마감되는 단계입니다.

open가 반대로 `is_ticketing_open` 이 false가 됩니다.
이제 client 가 예매 요청을 날려도 flag가 false로 되어있기에 모든 요청이 실패가 됩니다.

# setTimeout vs Cron.

이렇게 사이클을 설계하고나서 가장 크게 고려한건 이를 어떻게 진행시킬까? 였습니다.
주기를 다루는 대표적인 방식은 크게 setTimeout(or setInterval)과 Cron이 있습니다.

## cron+setTimeout 방식.

가장 먼저 시도한 방식은 setup 단계만 cron으로 설정하고
open, close는 setTimeout으로 설정했습니다.

1시 4분에 cron으로 setup 단계가 진행되고,
setTimeout으로 1분뒤 open,
그 3분뒤 close 가 진행되도록 했습니다.

### 비지니스 로직 간편화.

setTimeout으로 스케쥴링을 진행하면 비지니스 로직 자체는 굉장히 간편해집니다.

<img width="855" height="530" alt="image" src="https://github.com/user-attachments/assets/14d53d6b-5e2c-4f9d-8d02-cb282f5931c2" />

단순하게 특정시간 뒤에 다음 작업을 진행하기만 하면 됩니다.

### setTimeout의 시간 부정확성.

문제는 해당 방식으로는 시간이 부정확해진다는것입니다.

setTimeout으로 등록된 콜백은 즉시 실행되지 않습니다.
특정 시간이 지나면 Queue(매크로 큐)에 콜백이 쌓이고
Call Stack이 다 비어지면 그때가서 실행이 됩니다.

<img width="630" height="425" alt="image" src="https://github.com/user-attachments/assets/364c25a7-4f79-4783-8c6c-f1868e099965" />

그래서 특정 시간에 실행된다고 보장할 수가 없습니다.
심지어 티켓 예매 서버는 티켓팅이 계속 진행되어 상당히 바쁜 서버이므로
이러한 시간 부정확성은 무조건 발생한다고 봐야합니다.

실제로 데모 단계에서 이와 관련된 버그가 발생했고, 이때 해당 방식의 문제점을 파악할 수 있었습니다.

## 100% cron 방식.

이를 해결하기위해 100% cron 방식으로 변경했습니다.

- setup : 4분에 시작 5분마다 반복. `0 4/5 * * * *`
- open : 0분에 시작 5분마다 반복. `0 0/5 * * * *`
- close : 3분에 시작 5분마다 반복. `0 3/5 * * * *`

이렇게 변경하니 특정 시점에 서버가 바빠도 비교적 정확하게 작업을 수행할 수 있었습니다.

### 여전한 시간 부정확성.

하지만 아직도 시간은 부정확합니다.
정확히 1시 0분 0초에 작업이 시작되리란 보장은 없습니다.

하지만 이는 설계적으로 해결이 가능한 부분은 아닙니다.
또한 시간이 부정확하다는것도 어느 시간을 기준으로 하느냐에 따라 다른것입니다.

# 서버의 기동 시각과 티켓팅 스케쥴링.

이렇게 cron으로 티켓팅 스케쥴링을 구현하고 나서도 문제가 있었습니다.
서버가 몇분에 켜지느냐에 따라 특정 작업이 실행될수도 있고 아닐수도 있다는것입니다.

예를들어 1시 4분 30초에 켜지면 setup 단계는 건너뛰고 바로 open 단계가 실행되어버립니다.

저는 이러한 문제를 근본적으로 해결할려면 이전단계를 무사히 진행해야지만
다음 단계가 실행되게 해야한다고 판단했습니다.
(open이 될려면 이전 setup이 성공적으로 동작했음을 보장해야합니다.)

## 유한 상태 머신.

그래서 현재 사이클 단계인지를 나타내는 상태 코드를 사용하기로 했습니다.

<img width="163" height="125" alt="image" src="https://github.com/user-attachments/assets/c2351f58-cbbb-4bda-9ddb-e260fffd2499" />

각 단계별 수행 로직을 간단히 설명하면 다음과 같습니다.

- setup : 이전 단계가 error 거나 close일때 수행.
- open : 이전 단계가 setup일때 수행.
- close : 이전 단계가 open일때 수행.

(재밌는 점은 error가 발생하더라도 스케쥴링이 완전히 shut down 되는것이 아니라
setup 단계부터 다시 재개된다는 것입니다.)

이제 서버가 어느 단계에서 기동되는 정상적으로 다음 사이클을 진행할 수가 있게됩니다.