# YouSangSon

**Backend / Platform Engineer**

분산 백엔드와 AI Agent·RAG 서비스를 개발합니다.
코딩 에이전트가 이전 작업을 기억하고 코드 변경의 영향을 살펴볼 수 있도록 돕는 도구에도 관심이 있습니다.

I build distributed backends, AI agent and RAG services, and tools for coding agents.

[기술 블로그](https://yousangson.github.io/) · [공개 저장소](https://github.com/YouSangSon?tab=repositories)

## 하는 일과 관심사

- **백엔드·플랫폼** — Go·Kotlin 기반 서버, 메시징, 여러 데이터베이스를 연동하는 플랫폼을 설계하고 구현합니다.
- **Agent·RAG 서비스** — 에이전트 실행·대화 관리 기능과 문서 처리·검색을 답변 생성에 연결하는 RAG(검색 증강 생성) 서비스 기능을 개발합니다.
- **AI 에이전트 도구** — Claude Code·Codex를 위한 지속 메모리, 코드 변경 영향 분석, MCP(Model Context Protocol) 연동 도구를 만듭니다.
- **데이터 제품** — 투자 데이터 파이프라인, 자동매매 봇, 투자 SNS에 관심이 있습니다.

DDD, Clean Architecture, TDD와 이벤트 기반 설계를 활용합니다.

## 기술 글

### [닫힌 Go 채널이 CPU를 계속 쓰게 만든 이유](https://yousangson.github.io/posts/cpu-100-percent-goroutine-leak-fix/)

닫힌 채널의 수신이 즉시 완료되는 이유와 `select` 루프의 종료 조건을 예제로 살펴봅니다.
CPU를 쓰는 반복과 대기 중인 고루틴을 구분해 진단합니다.

### [Kafka와 Redis로 실시간 답변의 유실을 어디까지 복구할까](https://yousangson.github.io/posts/kafka-vs-redis-realtime-messaging/)

브로커에 이벤트를 저장한 뒤에도 브라우저는 답변을 놓칠 수 있습니다.
재접속 시 빠진 내용을 복구하려면 커서, 재생할 기록, 중복 처리에 어떤 역할을 맡겨야 하는지 설명합니다.

### [AtomMem: 언제 기억하고 언제 고칠지 학습하기](https://yousangson.github.io/posts/atommem-learned-memory-operations/)

논문 리뷰에서는 기억을 저장·검색·수정·삭제하는 도구와 그 도구를 선택하는 정책을 구분합니다.
작은 기억 상태 예시와 논문 실험을 따라가며 학습 효과와 비용, 적용 범위를 살펴봅니다.

[전체 글 보기 →](https://yousangson.github.io/)

## 사용 기술

- **언어**: Go · Kotlin · Python · TypeScript · Dart · Java · Shell
- **서버·앱**: Spring Boot · Gin · Fiber · Node.js · Flutter · Riverpod
- **데이터·메시징**: PostgreSQL · MySQL · MongoDB · Redis · Kafka · RabbitMQ · Qdrant · gRPC
- **클라우드·배포**: Google Cloud · Cloud Run · Kubernetes · Docker · GitHub Actions
- **AI·에이전트**: Claude · Codex · MCP · ONNX
- **개발·운영 도구**: k6 · Grafana · Apache Airflow · Postman · Notion · Slack
