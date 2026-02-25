# Colq, 단체 채팅방 프로젝트

## 뭐임?
- 슬랙 비슷한거. 로직은 디코, 슬랙하고 거의 같을거임.

## 내 GitHub
- https://github.com/Sephy314

## 스택
- Backend
  * API Frameworks
    - Springboot + Kotlin + WebFlux + Co-routine + R2DBC + Flyway(API Gateway, CRUD시 사용)
    - FastAPI + Python (ws처리)
  * Databases
    * PostgreSQL(메인 DB)
    * Redis (캐싱 및 세션스토어용)
    * SQLite3 (장애시 임시 채팅 저장용)
  * Infra
    * Docker Container (배포용. MSA 배포하기 좋음)
    * Ubuntu CLI (홈서버. 나중에 AWS 혹은 Google Cloud로 이전 계획)
    * Kafka (Archive)
  * DevOps
    * Git (버전 관리용. Trunkbased 전략 사용으로 CD/CI 이점 가져감)
    * GitHub (배포및 버전 관리용)
- Frontend
  - Vanila JS + Tailwind CSS + V0 (AI로 바이브코딩. SSR과 빠른 속도 위해 바닐라 JS사용)

## 비지니스 로직
User -> Client -> WAF(Cloud Flare) -> LB -> API Gateway(Springboot Cloud) -> BFF(Springboot) -> MSA APIs(Spring or FastAPI)

### 서비스들
- Stream Service : 실시간 채팅 구현. FastAPI사용
- Auth Service : 로그인, 회원가입등 담당. Springboot사용
- Workspace Service : 워크스페이스 생성, 유저 추가및 강퇴, 워크스페이스내 유저 권한 조정 등등을 담당. Springboot사용
- Notification Service : Push 메시지를 보냄. Springboot사용. 추후 구현 예정
- Archive Service : 채팅시 채팅 영구 저장용으로 Stream에서 영구 저장 요청 보냄. Redis에서 임시 저장한걸 Postgres에 영구 저장
- Payment Service : 추후 결재기능 구현시 제작 예정. 빌링등 다룰 예정.

### Github Repositorys
- Git 전략은 TrunkBased 전략.
- \*표시는 추가 예정. -표시는 추후 삭제 예정. 기본적으론 프라이빗이고 $는 퍼블릭 표시
---
- 현 Repo 4개
- 최종 Repo 12개 예정

---
- Colq-ApiGateway(Spring) : 게이트웨이 담당
- Colq-StreamService(Py) : WebSocket담당.
- Colq-Frontend(JS) : 프론트엔드

- Colq-MonolithMain(Spring)- : 임시 개발용. 추후 분해후 MSA 적용 예정

- Colq-AuthService(Spring)* : 회원 로직 담당
- Colq-ArchiveService(Spring)* : 채팅 영구 저장 로직 담당. 추후 Kafka도임 예정
- Colq-WorkspaceService(Spring)* : Workspace 생성, 삭제, Workspace내 유저 추가, 삭제, 권한조정용
- Colq-NotificationService(Spring)* : 알림 로직 담당
- Colq-PaymentsServiceService(Spring)* : 빌링 구현 예정

- Colq-AdminService(Spring)* : 어드민 패널 로직 담당
- Colq-AdminFrontend(JS)* : 어드민 패널용 프론트앤드

- Colq-Infra(etc)* : DockerFile, ReadME등 DevOps등에 필요한 파일 작성 예정

- Colq(MD)$* : 퍼블릭용 리포지토리. 사용법, 로직등 소개

---

#### 서비스 개발 로드맵
- Gate way -> Stream외 서비스는 Monolith, 스트림은 FastAPI으로 재작.
- 스트림 서비스는 Fastapi으로 구현해야하니 처음부터 그리하도록 구현
- 추후 Monolith에서 서비스 빼서 MSA로 전환후 CloudFlare붙여서 WAF단 구성
- Docker로 img파일 만든후 DockerCompose로 배포
- 개발 예상기간 약 6개월

---
### 인증인가 전략
- 외부에서는 Session기반 인증. API Gateway가 Redis 세션스토어를 이용하여 세션 검증후 내부용 JWT생성후 내부 MSA끼리는 JWT로 인증. Stateless와 Zero trust전략을 동시에 가짐.
---
### 보안 전략
- CloudFlare를 WAF단으로 사용해 DOS공격 방어.내부에서는 JWT를 사용해 Zero trust전략을 통하여 보안 이점. 외부에서는 Session사용해 보안 강화

- 장애 대응시 악의적인 에러 발생으로 인한 장애 판단 오류를 막기 위해 DB및 서버 오류시 5**코드 혹은 커스텀 오류 코드만 장애 카운트에 추가. 장애 한번 발생하고 그후 안날경우를 대비해 스케쥴러로 시간마다 에러 카운트 초기화
---
### 장애 대응
- Stream Service가 Archive에 Req에 날리고 인터널 에러가 나면 재시도 요청을 날림. 다음 상황이 3회 이상 지속시 서비스 장애로 판단내고 프론트엔드에는 장애 페이지 표시 요청. 저장되진 못한 채팅들은 SQLite에 저장후 추후 장애 복구 이후 어드민 패널에서 영구 저장 리퀘스트 날리면 SQLite내 chat들 PostgreSQL에 영구 저장후 Sqlite DB 초기화(Dump로 인한 불필요한 데이터 저장 막음)

- 아 근데 나중에 Kafka도입으로 없어질듯. 임시 정책임
---
### 수익화 전략
1. 프리미엄 요금제 (추후 빌링 구현 필요. TossPayments, Paypal Billing API사용.)
2. 광고 (Google Ad로 광고 달기. 단 디자인에 불이익)
3. 도네이션 (후원 계좌 개설. 수익은 0에 가까움)
