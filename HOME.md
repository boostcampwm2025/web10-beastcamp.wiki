<img src="https://github.com/user-attachments/assets/c83574ef-a460-4e06-9490-2c34d056ac81" width="1000"/>

<br/>
<br/>

**티켓팅 시뮬레이터**는 경쟁이 치열한 공연 티켓팅을 앞둔 사람들을 위한 실전 연습 서비스입니다.

> 🎫 실전과 유사한 티켓팅 환경을 제공하는 하이퍼 리얼리즘 티켓팅 시뮬레이터

단순한 클릭 게임이 아닌, **날짜 선택 예매버튼 활성화부터 좌석 선택 좌석 결제하러가기 버튼 클릭까지, 전체 E2E 프로세스**를 실제 환경과 유사하게 구현하는것이 목표입니다. 봇을 활용한 가상 트래픽 생성으로 실제 경쟁 상황을 재현하고, 단계별 소요 시간 분석을 통해 약점을 파악하고 개선할 수 있습니다.

## 팀원 소개
<table>
  <tr>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/de6d9fe8-09df-4320-a688-4bdb42ac0470" width="120"><br>
      <b>Jerry</b>
    </td>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/9a4c1b24-6dba-4146-925d-1ca42fc9e148" width="120"><br>
      <b>Parrot</b>
    </td>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/eee30aa1-ecf8-46c8-8591-dc65ab354287" width="120"><br>
      <b>Happy</b>
    </td>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/ac219718-515d-4183-b938-9eab324dfd28" width="120"><br>
      <b>Jude</b>
    </td>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/0d5ac7dc-6fb4-4c1a-b9a4-057f09bcf186" width="120"><br>
      <b>Chad</b>
    </td>
  </tr>

  <!-- 캠퍼 ID (sub 전용 행) -->
  <tr>
    <td align="center"><a href="https://github.com/viixix">J285_함형민</a></td>
    <td align="center"><a href="https://github.com/flowersayo">J042_김서연</a></td>
    <td align="center"><a href="https://github.com/ParkTjgus">J110_박서현</a></td>
    <td align="center"><a href="https://github.com/JichanPark12">J124_박지찬</a></td>
    <td align="center"><a href="https://github.com/shininghyunho">J277_최현호</a></td>
  </tr>

  <tr>
    <td align="center">Backend Leader</td>
    <td align="center">UI/UX Leader</td>
    <td align="center">Project Leader/MC</td>
    <td align="center">Frontend Leader</td>
    <td align="center">DevOps Leader</td>
  </tr>
</table>

## 🎯 주요 기능

**1. 모의 티켓팅 시뮬레이션**

실제 티켓팅 환경과 동일한 흐름으로 **예매 버튼 활성화 → 날짜/회차 선택 → 대기열 → 보안문자 → 좌석 선택 → 예매 완료**까지의 과정을 그대로 구현했습니다. 봇을 활용해 실제 상황과 유사한 수준의 가상 트래픽을 생성하여 실존 트래픽 경쟁에 가까운 환경을 제공합니다.

**2. 티켓팅 결과 피드백 제공**

각 단계별 소요 시간 측정(접속, 대기열, 보안문자, 좌석선택), 전체 소요 시간, 전체 사용자 대비 순위를 제공하여 자신의 약점을 파악하고 집중 연습할 수 있습니다.

**3. 실제 티켓팅 정보 연동**

Yes24, 인터파크 등 실제 다가오는 공연의 티켓팅 정보와 예정된 티켓팅 일정을 제공하여 실전 준비를 돕습니다.

**4. 네트워크 환경 점검**

현재 환경의 네트워크 속도·ping 값을 확인해 티켓팅 시 성공률에 중요한 네트워크 상태 정보를 표시합니다.

## 기술적 의사 결정 근거(ADR)


ADR 문서명 | 작성자
-- | --
기술 스택 선정 이유 |  
모노레포 pnpm을 도입한 이유 | Parrot
공연장 좌석 렌더링 방식 | Jude + Chad
티켓팅 중복 예매 방지 |  Chad
모의 트래픽(봇) 발생 원리 |  Jerry
티켓팅 대기열 시스템 동작 알고리즘 |  Jerry
티켓팅 스케쥴링 방식 |  Chad
대규모 트래픽을 감당하는 예매 시스템 아키텍처 확장 |  Parrot
