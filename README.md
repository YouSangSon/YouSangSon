# YouSangSon

**Developer**

분산 백엔드와 AI Agent·RAG 서비스를 개발합니다.
코딩 에이전트가 이전 작업을 기억하고 코드 변경의 영향을 살펴볼 수 있도록 돕는 도구에도 관심이 있습니다.

I build distributed backends, AI agent and RAG services, and tools for coding agents.

[기술 블로그](https://yousangson.github.io/) · [공개 저장소](https://github.com/YouSangSon?tab=repositories)

## 서비스 개발 경험

### Agent Service

Python 기반 에이전트 서비스에서 모델·MCP(Model Context Protocol) 도구 실행 설정과 대화 복원 기능을 개발합니다.
도구 호출과 결과를 연결하고 승인 대기 뒤 실행을 재개할 때 실행 상태와 현재 권한을 확인하는 기능을 다룹니다.

### RAG Service

문서를 검색해 답변의 근거로 사용하는 RAG(검색 증강 생성) 서비스의 파싱·임베딩·벡터 저장 및 검색 기능을 개발합니다.
문서 재처리와 삭제 과정의 데이터 일관성, 새 처리 결과를 검색에 공개하는 시점을 다룹니다.

### Backend / Platform

Go·Kotlin 기반 서버와 API Gateway를 개발하며 인증·권한, 데이터 저장, 비동기 메시징을 연결합니다.
DDD, Clean Architecture, TDD와 이벤트 기반 설계를 활용합니다.

## 만드는 도구와 관심사

- **AI 에이전트 도구** — Claude Code·Codex를 위한 지속 메모리, 코드 변경 영향 분석, MCP 연동 도구를 만듭니다.
- **데이터 제품** — 투자 데이터 파이프라인, 자동매매 봇, 투자 SNS에 관심이 있습니다.

## 기술 글

### [닫힌 Go 채널이 CPU를 계속 쓰게 만든 이유](https://yousangson.github.io/posts/cpu-100-percent-goroutine-leak-fix/)

닫힌 채널의 수신이 즉시 완료되는 이유와 `select` 루프의 종료 조건을 예제로 살펴봅니다.
CPU를 쓰는 반복과 대기 중인 고루틴을 구분해 진단합니다.

### [Kafka와 Redis로 실시간 답변의 유실을 어디까지 복구할까](https://yousangson.github.io/posts/kafka-vs-redis-realtime-messaging/)

브로커에 이벤트를 저장한 뒤에도 브라우저는 답변을 놓칠 수 있습니다.
재접속 시 빠진 내용을 복구하려면 커서, 재생할 기록, 중복 처리에 어떤 역할을 맡겨야 하는지 설명합니다.

### [파일을 바꾸었는데 답변은 왜 옛 문서를 인용할까](https://yousangson.github.io/posts/immutable-versions-through-rag-pipeline/)

RAG에서 원본 문서의 버전과 검색에 공개한 색인 버전을 구분합니다.
문서 재처리 중 부분 결과나 이전 버전이 검색·인용에 섞이는 과정을 예제로 설명합니다.

[전체 글 보기 →](https://yousangson.github.io/)

## 사용 기술

- **언어**: Go · Kotlin · Python · TypeScript · Dart · Java · Shell
- **서버·앱**: Spring Boot · Gin · Fiber · Node.js · Flutter · Riverpod
- **데이터·메시징**: PostgreSQL · MySQL · MongoDB · Redis · Kafka · RabbitMQ · Qdrant · gRPC
- **클라우드·배포**: Google Cloud · Cloud Run · Kubernetes · Docker · GitHub Actions
- **AI·에이전트**: Claude · Codex · MCP · RAG · 임베딩 · 벡터 검색 · ONNX
- **개발·운영 도구**: k6 · Grafana · Apache Airflow · Postman · Notion · Slack
