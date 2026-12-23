<img src="https://github.com/user-attachments/assets/b369071c-3d64-4f57-b8a6-773e9c576610" width="100%" alt="창밖에 눈이 내리는 개발자의 방 픽셀 아트" />

# 백엔드 개발자 전승현

개발부터 배포, 장애 대응까지 직접 맡아 온 백엔드 개발자입니다.<br>
문제가 생기면 로그와 수치로 원인을 찾고, 해결 과정을 [기술 블로그](https://ddong-kka.tistory.com/)에 기록합니다.

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/results-dark.svg" />
  <img src="./assets/results-light.svg" width="100%" alt="개선 전후 비교. AI 채팅 모델 timeout 5.6%에서 0%, AI 모델 입력 컨텍스트 9.8만 자에서 1.9만 자, 리뷰 10만 건 집계 3.8초에서 0.2초, 일반 상품 처리 지연 234ms에서 7ms" />
</picture>

<br>

## 경력

**㈜유비엔 AI솔루션개발팀**, 백엔드 개발 (계약직)<br>
2026.07 - 2026.12

### 팜톡톡

스마트팜 AI 챗봇 서비스입니다. 3명이 함께 개발했고, 저는 백엔드를 맡아 AWS 인프라 구축과 배포 자동화까지 단독으로 진행했습니다. (2026.08 - 2026.12)

`Java 17` `Spring Boot 3.4` `Spring AI` `JPA` `MariaDB` `Nginx` `AWS` `GitHub Actions`

- **채팅 모델 timeout 5.6% → 0%** (수정 후 818건 기준)<br>
  유휴 상태 이후 첫 AI 요청이 간헐적으로 실패했습니다. tcpdump와 VPC Flow Logs로 만료된 TCP 커넥션이 재사용되는 것을 확인하고, AI 전용 커넥션 풀을 분리해 유휴 커넥션을 먼저 제거했습니다.

- **모델 입력 컨텍스트 80% 감소** (9.8만 자 → 1.9만 자, QA 기준)<br>
  모델이 무관한 Tool을 부르거나 같은 Tool을 반복 호출했습니다. 요청 의도별로 쓸 수 있는 Tool을 서버에서 제한하고, 동일한 호출은 기존 결과를 재사용했습니다.

- **무중단 배포 자동화**<br>
  GitHub Actions와 CodeDeploy로 테스트, 빌드, Blue/Green 배포를 자동화했습니다. 문제가 생기면 직전 버전으로 롤백할 수 있고, CloudWatch 경보로 이상을 알립니다.

### AI 영농일지

음성과 텍스트를 AI로 정리해 영농일지로 저장하는 사내 공용 서버입니다. 프론트엔드 1명과 함께 개발했고, 백엔드 설계부터 운영까지 전담했습니다. (2026.07 - 2026.12)

`Java 17` `Spring Boot 3.5` `Spring AI` `Spring Security` `JPA` `QueryDSL` `MariaDB`

- **AI 호출이 실패해도 원문 보존**<br>
  AI 호출을 트랜잭션에 묶으면 실패할 때 사용자 원문까지 롤백됩니다. 원문을 먼저 저장한 뒤 AI를 호출하고, 원문, 초안, 확정본을 단계별로 저장했습니다.

- **월간 달력 API 호출 3~4회 → 1회**<br>
  Window Function을 쓴 단일 쿼리로 통합했습니다. 목록의 이미지와 키워드는 일괄 조회해 N+1 문제도 해결했습니다.

- **서비스별 데이터 격리**<br>
  여러 서비스가 연동해 사용자 ID가 겹칠 수 있었습니다. JWT 발급자와 사용자 ID를 함께 데이터 소유 기준으로 삼아, 자체 회원 테이블 없이 격리했습니다.

- **재배포 없는 모델 변경**<br>
  코드에 고정돼 있던 모델과 프롬프트 설정을 DB로 옮기고, 사용자별로 모델을 할당해 여러 LLM을 함께 운영했습니다.

<br>

## 프로젝트

### [TakenSeat](https://github.com/jjsh0208/TakenSeat)

뮤지컬과 콘서트 티켓팅 플랫폼입니다. 백엔드 5명 중 결제와 리뷰 도메인, 인프라 설계, CI/CD를 맡았습니다. (2025.04 - 2025.05)

`Java` `Spring Boot` `MySQL` `Redis` `Kafka` `TossPayments API` `Docker`

- **리뷰 10만 건 집계 3.8초 → 0.2초**<br>
  공연마다 반복하던 조회를 한 번의 일괄 조회로 바꾸고, Redis Pipeline으로 한꺼번에 저장했습니다. [개선 과정 읽기](https://ddong-kka.tistory.com/61)

- **DB 락 경합 완화**<br>
  동시 요청을 Redis `INCR`로 처리하고, 5분 주기 Write-Back으로 DB에 반영했습니다.

- **외부 결제 장애 격리**<br>
  Kafka 비동기 이벤트와 Saga 패턴을 도입해 외부 결제 지연이 다른 기능으로 번지지 않게 했습니다.

- **결제 도메인 책임 분리**<br>
  마일리지와 쿠폰 차감을 예매 도메인으로 옮겨 결제 도메인은 결제만 처리하게 했습니다. [분리한 이유 읽기](https://ddong-kka.tistory.com/36)

### [DeliverySquad 10](https://github.com/jjsh0208/b2b-service-platform)

물류 관리와 배송 플랫폼입니다. 백엔드 4명 중 주문, 상품, 업체 도메인을 맡았습니다. 설계 기록은 [팀 위키](https://github.com/DevSquad10/b2b-service-platform/wiki)에 있습니다. (2025.03)

`Java` `Spring Boot` `PostgreSQL` `Redis` `RabbitMQ`

- **일반 상품 처리 지연 234ms → 7ms**<br>
  이벤트 상품에 몰린 요청이 다른 상품의 구매까지 늦췄습니다. 상품 ID 기준으로 큐를 나누고 Redis 분산 락을 적용해 부하를 격리했습니다. [격리 과정 읽기](https://ddong-kka.tistory.com/83)

- **재고 초과 판매 0건** (10,000건 부하 테스트 기준)<br>
  Facade 패턴으로 분산 락 해제와 DB 커밋의 생명주기를 분리했습니다.

- **무한 재시도 방지**<br>
  배송 생성 재시도를 Redis로 세어 3회로 제한하고, 그래도 실패하면 주문을 실패 처리했습니다. [해결 과정 읽기](https://ddong-kka.tistory.com/27)

<br>

## 기술

<table>
<tr><td nowrap><b>백엔드</b></td><td>Java, Spring Boot, Spring AI, Spring Security, JPA, QueryDSL</td></tr>
<tr><td nowrap><b>데이터베이스</b></td><td>MySQL, MariaDB, PostgreSQL, Redis</td></tr>
<tr><td nowrap><b>메시징</b></td><td>Kafka, RabbitMQ</td></tr>
<tr><td nowrap><b>인프라</b></td><td>AWS (EC2, CloudFront, CodeDeploy), Nginx, Docker, GitHub Actions</td></tr>
</table>

## 학력과 자격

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
<summary>알고리즘 티어와 키우는 동물들</summary>
<br>
<div align="center">

[![solved.ac 티어](http://mazassumnida.wtf/api/v2/generate_badge?boj=jjssh0208)](https://solved.ac/jjssh0208)

<a href="https://www.gitanimals.org/en_US?utm_medium=image&utm_source=jjsh0208&utm_content=farm"><img src="https://render.gitanimals.org/farms/jjsh0208" width="440" height="280" alt="GitAnimals 농장" /></a>

![포켓몬 카드](https://pokereadme.murilonoguez.com.br/api?user=jjsh0208&pokes=377,378,379,486,894,895&names=%EB%A0%88%EC%A7%80%EB%9D%BD,%EB%A0%88%EC%A7%80%EC%95%84%EC%9D%B4%EC%8A%A4,%EB%A0%88%EC%A7%80%EC%8A%A4%ED%8B%B8,%EB%A0%88%EC%A7%80%EA%B8%B0%EA%B0%80%EC%8A%A4,%EB%A0%88%EC%A7%80%EC%97%90%EB%A0%88%ED%82%A4,%EB%A0%88%EC%A7%80%EB%93%9C%EB%9E%98%EA%B3%A0&bg=rain)

</div>
</details>
