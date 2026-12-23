<img src="https://github.com/user-attachments/assets/b369071c-3d64-4f57-b8a6-773e9c576610" width="100%" alt="창밖에 눈이 내리는 개발자의 방 픽셀 아트" />

# 전승현, Backend Developer

기능을 만드는 일만큼 서비스를 안정적으로 운영하는 일에도 관심이 많습니다.<br>
문제가 생기면 로그와 수치부터 확인하고, 해결한 과정은 [블로그](https://ddong-kka.tistory.com/)에 정리하고 있습니다.

## What I Do

<table>
<tr>
<td width="48"><img src="./assets/icon-chatbot.svg" width="48" height="48" alt="" /></td>
<td><b>AI 챗봇의 백엔드를 개발하고 운영합니다</b><br>AI 응답이 가끔 실패하던 원인을 네트워크 패킷까지 살펴 찾아냈고, timeout을 5.6%에서 0%로 줄였습니다.</td>
</tr>
<tr>
<td width="48"><img src="./assets/icon-server.svg" width="48" height="48" alt="" /></td>
<td><b>서버를 구축하고 배포를 자동화합니다</b><br>AWS 운영 환경을 혼자 구축했습니다. 코드를 병합하면 서비스 중단 없이 새 버전이 배포됩니다.</td>
</tr>
<tr>
<td width="48"><img src="./assets/icon-speed.svg" width="48" height="48" alt="" /></td>
<td><b>느린 작업을 빠르게 만듭니다</b><br>티켓팅 프로젝트에서 리뷰 10만 건을 집계하는 시간을 3.8초에서 0.2초로 줄였습니다.</td>
</tr>
<tr>
<td width="48"><img src="./assets/icon-stock.svg" width="48" height="48" alt="" /></td>
<td><b>주문이 몰려도 재고가 어긋나지 않게 합니다</b><br>물류 프로젝트에서 10,000건으로 부하 테스트를 했을 때 초과 판매가 한 건도 없었습니다.</td>
</tr>
</table>

## Tech Stack

<table>
<tr><td nowrap><b>Backend</b></td><td>Java, Spring Boot, Spring AI, Spring Security, JPA, QueryDSL</td></tr>
<tr><td nowrap><b>Database</b></td><td>MySQL, MariaDB, PostgreSQL, Redis</td></tr>
<tr><td nowrap><b>Messaging</b></td><td>Kafka, RabbitMQ</td></tr>
<tr><td nowrap><b>Infra</b></td><td>AWS (EC2, CloudFront, CodeDeploy), Nginx, Docker, GitHub Actions</td></tr>
</table>

## Work Experience

**㈜유비엔 AI솔루션개발팀**, 백엔드 개발 (계약직)<br>
2026.07 - 2026.12

### 팜톡톡

2026.08 - 2026.12<br>
스마트팜 AI 챗봇 서비스입니다. 3명이 함께 개발했고, 저는 백엔드를 맡았습니다. AWS 인프라와 배포 환경은 혼자 구축했습니다.

`Java 17` `Spring Boot 3.4` `Spring AI` `JPA` `MariaDB` `Nginx` `AWS` `GitHub Actions`

- **채팅 모델 timeout 5.6% → 0%** (수정 후 818건 기준)<br>
  한동안 요청이 없다가 들어온 첫 AI 요청이 가끔 실패했습니다. tcpdump와 VPC Flow Logs를 분석해 보니 AWS에서 이미 만료된 TCP 커넥션을 다시 쓰고 있었습니다. AI 전용 커넥션 풀을 따로 두고, 만료되기 전에 유휴 커넥션을 먼저 정리하도록 바꿨습니다.

- **모델 입력 컨텍스트 80% 감소** (9.8만 자 → 1.9만 자, QA 기준)<br>
  모델이 요청과 상관없는 Tool을 부르거나 같은 Tool을 여러 번 호출해 입력이 커졌습니다. 요청 의도에 맞는 Tool만 쓸 수 있게 서버에서 제한하고, 같은 호출은 이전 결과를 재사용했습니다.

- **무중단 배포 자동화**<br>
  main 브랜치에 병합하면 GitHub Actions와 CodeDeploy가 테스트와 빌드를 거쳐 Blue/Green 방식으로 배포합니다. 새 버전에 문제가 있으면 직전 버전으로 되돌릴 수 있고, 이상이 생기면 CloudWatch 경보가 이메일로 옵니다.

### AI 영농일지

2026.07 - 2026.12<br>
말이나 글로 입력한 내용을 AI가 영농일지로 정리해 주는 사내 공용 서버입니다. 프론트엔드 개발자 1명과 함께 만들었고, 백엔드는 설계부터 운영까지 전담했습니다.

`Java 17` `Spring Boot 3.5` `Spring AI` `Spring Security` `JPA` `QueryDSL` `MariaDB`

- **AI 호출이 실패해도 원문 보존**<br>
  AI 호출을 DB 트랜잭션 안에 넣으면, 호출이 실패할 때 사용자가 입력한 원문까지 롤백됩니다. 그래서 원문을 먼저 저장한 다음 AI를 호출하고, AI 초안과 확정본도 단계별로 저장했습니다.

- **월간 달력 API 호출 3~4회 → 1회**<br>
  달을 넘길 때마다 API를 3~4번 호출해 1초쯤 기다려야 했습니다. Window Function을 써서 쿼리 하나로 합치고, 목록의 이미지와 키워드도 한꺼번에 조회해 N+1 문제를 없앴습니다.

- **서비스별 데이터 격리**<br>
  여러 서비스가 함께 쓰는 서버라 사용자 ID가 겹칠 수 있었습니다. JWT 발급자로 서비스를 구분하고 사용자 ID와 묶어 데이터의 주인을 판별했습니다. 회원 테이블을 따로 만들지 않고도 데이터를 나눌 수 있었습니다.

- **재배포 없는 모델 변경**<br>
  AI 모델이 코드에 고정돼 있어 바꿀 때마다 다시 배포해야 했습니다. 모델과 프롬프트 설정을 DB로 옮기고 사용자별로 모델을 지정할 수 있게 해, 여러 LLM을 함께 운영했습니다.

## Projects

### TakenSeat &nbsp;<a href="https://github.com/jjsh0208/TakenSeat"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/link-github-dark.svg" /><img src="./assets/link-github-light.svg" height="24" align="absmiddle" alt="TakenSeat GitHub 저장소" /></picture></a> <a href="https://github.com/toolatebro/TakenSeat/wiki"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/link-wiki-dark.svg" /><img src="./assets/link-wiki-light.svg" height="24" align="absmiddle" alt="TakenSeat 팀 위키" /></picture></a>

2025.04 - 2025.05<br>
뮤지컬과 콘서트 티켓팅 플랫폼입니다. 백엔드 개발자 5명이 함께 만들었고, 저는 결제와 리뷰 도메인을 개발하면서 인프라 설계와 CI/CD 구축도 맡았습니다.

`Java` `Spring Boot` `MySQL` `Redis` `Kafka` `TossPayments API` `Docker`

- **리뷰 10만 건 집계 3.8초 → 0.2초**<br>
  공연마다 따로 보내던 쿼리를 일괄 조회 한 번으로 바꾸고, 결과는 Redis Pipeline으로 모아서 저장했습니다. [개선 과정 읽기](https://ddong-kka.tistory.com/61)

- **DB 락 경합 완화**<br>
  동시 요청이 몰리면 DB 락 경합이 생겼습니다. Redis `INCR`로 먼저 처리하고, 5분마다 모아서 DB에 반영하는 Write-Back 방식으로 바꿨습니다.

- **외부 결제 장애 격리**<br>
  TossPayments 응답이 늦어지면 전체 장애로 이어질 위험이 있었습니다. Kafka로 이벤트를 비동기 처리하고 Saga 패턴을 적용해, 결제 지연이 다른 기능으로 번지지 않게 했습니다.

- **결제 도메인 책임 분리**<br>
  결제 서비스가 마일리지와 쿠폰 차감까지 처리하고 있었습니다. 차감은 예매 도메인으로 옮기고, 결제 도메인은 결제만 하도록 정리했습니다. [분리한 이유 읽기](https://ddong-kka.tistory.com/36)

### DeliverySquad 10 &nbsp;<a href="https://github.com/jjsh0208/b2b-service-platform"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/link-github-dark.svg" /><img src="./assets/link-github-light.svg" height="24" align="absmiddle" alt="DeliverySquad 10 GitHub 저장소" /></picture></a> <a href="https://github.com/DevSquad10/b2b-service-platform/wiki"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/link-wiki-dark.svg" /><img src="./assets/link-wiki-light.svg" height="24" align="absmiddle" alt="DeliverySquad 10 팀 위키" /></picture></a>

2025.03<br>
물류 관리와 배송 플랫폼입니다. 백엔드 개발자 4명이 함께 만들었고, 저는 주문, 상품, 업체 도메인을 개발했습니다.

`Java` `Spring Boot` `PostgreSQL` `Redis` `RabbitMQ`

- **일반 상품 처리 지연 234ms → 7ms**<br>
  이벤트 상품에 주문이 몰리면 다른 상품의 구매까지 느려졌습니다. 상품 ID를 기준으로 큐를 나누고 Redis 분산 락을 적용해, 한 상품에 몰린 부하를 격리했습니다. [격리 과정 읽기](https://ddong-kka.tistory.com/83)

- **재고 초과 판매 0건** (10,000건 부하 테스트 기준)<br>
  분산 락이 풀리는 시점과 DB 커밋 시점이 어긋나면 재고보다 많이 팔릴 수 있었습니다. Facade 패턴으로 둘의 생명주기를 분리해 막았습니다.

- **무한 재시도 방지**<br>
  배송 담당자가 없으면 배송 생성 요청이 끝없이 반복됐습니다. Redis에 재시도 횟수를 기록해 3번까지만 다시 시도하고, 그래도 안 되면 주문을 실패로 처리했습니다. [해결 과정 읽기](https://ddong-kka.tistory.com/27)

## Education & Certifications

<table>
<tr><td nowrap>2025.03 - 2026.02</td><td>영남이공대학교 소프트웨어콘텐츠학과 (4년제) 졸업</td></tr>
<tr><td nowrap>2022.03 - 2025.02</td><td>영남이공대학교 소프트웨어콘텐츠계열 졸업</td></tr>
<tr><td nowrap>2025.02 - 2025.05</td><td>내일배움캠프 AI를 활용한 백엔드 아키텍처 심화 과정</td></tr>
<tr><td nowrap>2024.04 - 2024.07</td><td>Codyssey X Daegu 2기</td></tr>
<tr><td nowrap><b>자격증</b></td><td>정보처리기사 (2025.12), 리눅스마스터 2급 (2024.03), SQLD (2023.10)</td></tr>
</table>

<br>

<img src="./game.gif" width="100%" alt="GitHub 기여 그래프로 만든 슈팅 게임" />

<details>
<summary>solved.ac 티어와 키우는 동물들</summary>
<br>
<div align="center">

[![solved.ac 티어](http://mazassumnida.wtf/api/v2/generate_badge?boj=jjssh0208)](https://solved.ac/jjssh0208)

<a href="https://www.gitanimals.org/en_US?utm_medium=image&utm_source=jjsh0208&utm_content=farm"><img src="https://render.gitanimals.org/farms/jjsh0208" width="440" height="280" alt="GitAnimals 농장" /></a>

![포켓몬 카드](https://pokereadme.murilonoguez.com.br/api?user=jjsh0208&pokes=377,378,379,486,894,895&names=%EB%A0%88%EC%A7%80%EB%9D%BD,%EB%A0%88%EC%A7%80%EC%95%84%EC%9D%B4%EC%8A%A4,%EB%A0%88%EC%A7%80%EC%8A%A4%ED%8B%B8,%EB%A0%88%EC%A7%80%EA%B8%B0%EA%B0%80%EC%8A%A4,%EB%A0%88%EC%A7%80%EC%97%90%EB%A0%88%ED%82%A4,%EB%A0%88%EC%A7%80%EB%93%9C%EB%9E%98%EA%B3%A0&bg=rain)

</div>
</details>
