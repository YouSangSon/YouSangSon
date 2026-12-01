<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:4c51bf,100:0e7490&fontColor=ffffff&height=180&section=header&text=YouSangSon&fontSize=56&fontAlignY=36&desc=Backend%20%26amp%3B%20AI%20Agent%20Developer&descAlignY=56" alt="YouSangSon" width="100%">
</p>

<p align="center">
  분산 백엔드와 AI Agent 서비스를 개발합니다.<br>
  코딩 에이전트가 이전 작업을 기억하고 코드 변경의 영향을 살펴볼 수 있도록 돕는 도구를 만들고 있습니다.
</p>

<p align="center">
  <sub>I build distributed backends and AI agent services, and I make tools that help coding agents remember past work and trace the impact of code changes.</sub>
</p>

<p align="center">
  <a href="https://yousangson.github.io/"><img src="https://img.shields.io/badge/Blog-yousangson.github.io-4c51bf?style=for-the-badge&logo=githubpages&logoColor=white" alt="Blog"></a>
  <a href="https://github.com/YouSangSon?tab=repositories"><img src="https://img.shields.io/badge/Repositories-181717?style=for-the-badge&logo=github&logoColor=white" alt="Repositories"></a>
</p>

<p align="center">
  <img src="./profile-summary-card-output/transparent/3-stats.svg" height="160" alt="GitHub stats">
  <img src="./profile-summary-card-output/transparent/2-most-commit-language.svg" height="160" alt="Most commit language">
</p>

## 🧵 프로젝트 · Projects

<table>
<tr>
<td width="50%" valign="top">

### [Ariadne](https://github.com/YouSangSon/Ariadne)

**통합 에이전트 하네스 · Integrated agent harness**

사용자의 목표를 실행과 검증으로 잇는 에이전트 하네스입니다. 필요한 문맥·도구·실행기를 연결하고 결과를 확인해, 같은 설명과 탐색을 반복하는 데 드는 모델 사용량을 줄이는 것이 목표입니다. 현재는 요구사항·문맥·기억·도구 연결의 기반을 제공하며, 자동 배정·실행·재개는 개발 중입니다.

<sub>An agent harness that connects a user's goal to execution and verification. It links the context, tools and runners a task needs and checks the result, aiming to cut the model usage spent on re-explaining goals and re-finding material. It currently provides the groundwork for requirements, context, memory and tool connections; automatic assignment, execution and resumption are in development.</sub>

<img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript">

</td>
<td width="50%" valign="top">

### [Kairos](https://github.com/YouSangSon/Kairos)

**개인 투자 운용 시스템 · Personal investment system**

정보 수집부터 판단·투자·리밸런싱·복기까지 잇는 장기 자산 형성용 투자 운용 시스템입니다. local-first 구조로, Flutter가 iOS·Android·web을 맡고 Go가 원장·브로커·주문·리스크를, Python이 연구와 백테스트를 담당합니다. 현재 실거래는 비활성이며 원장·포트폴리오, 연구·백테스트, 로컬 모의 실행이 기반입니다.

<sub>An investment system for long-term wealth building that connects data collection, decisions, trading, rebalancing and review. It is local-first: Flutter serves iOS, Android and web, Go owns the ledger, broker, orders and risk, and Python handles research and backtesting. Live trading is disabled; the current base is the ledger and portfolio, research and backtests, and local paper execution.</sub>

<img src="https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white" alt="Go"> <img src="https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white" alt="Flutter"> <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">

</td>
</tr>
</table>

## ✍️ 최근 글 · Recent posts

글은 한국어로 씁니다. <sub>Posts are written in Korean.</sub>

- **[AI 작업이 늘수록 정신없는 이유: 판단할 일을 대기열에 남기기](https://yousangson.github.io/posts/ai-brain-fry-decision-queue/)** `2026-11-09`<br>
  코딩 에이전트의 실행과 사람의 판단을 작업 카드로 나누고, 결정 대기와 완료를 구별해 다음 행동을 기록하는 방법을 다룹니다.<br>
  <sub>Why juggling more AI tasks feels chaotic: separating agent execution from human decisions with task cards and a decision queue.</sub>
- **[LLM이 만드는 확장 기능, 어디까지 권한을 줄 것인가](https://yousangson.github.io/posts/extensible-software-capability-boundaries/)** `2026-11-09`<br>
  사용자 코드를 실행하는 제품에서 실행 격리, 좁은 기능 호출 권한, 결과 검증의 역할을 읽기 목록 분류 예시로 구별합니다.<br>
  <sub>How much power to give LLM-written extensions: isolation, narrow capability grants and result checks, shown with a reading-list example.</sub>
- **[AI 에이전트가 일을 끝냈을 때, 무엇을 확인해야 할까](https://yousangson.github.io/posts/critical-thinking-with-agents/)** `2026-11-04`<br>
  작업 위임과 판단 포기의 차이를 정리하고, 통과하는 테스트가 요구사항을 놓치는 정렬 예제로 검증 범위를 살펴봅니다.<br>
  <sub>What to check when an agent says it is done: delegation versus giving up judgment, and a sorting example where passing tests miss the requirement.</sub>
- **[Akasha 검색 평가, 18개를 모두 찾고도 탈락한 이유](https://yousangson.github.io/posts/akasha-retrieval-qualification/)** `2026-10-29`<br>
  recall@5가 1.0이어도 비슷한 오답이 정답보다 앞설 수 있습니다. 다국어 기억 검색 평가에서 정답 포함과 순위를 나눠 봅니다.<br>
  <sub>Why a retriever that found all 18 answers still failed: separating recall from ranking in multilingual memory search.</sub>
- **[Distributed Snapshots — Chandy·Lamport: 파일이 정상이어도 백업 상태가 틀리는 이유](https://yousangson.github.io/posts/chandy-lamport-consistent-snapshots/)** `2026-10-29`<br>
  서로 다른 시점의 정상 파일을 모으면 존재할 수 없는 상태가 생기는 이유를 송금 예제로 설명하고, marker와 FIFO 가정을 살펴봅니다.<br>
  <sub>Why valid files can still add up to an impossible backup: consistent snapshots, markers and the FIFO assumption, explained with a money-transfer example.</sub>

<p align="right"><a href="https://yousangson.github.io/">전체 글 보기 · All posts →</a></p>

## 💼 하는 일 · What I work on

- **Agent Service** — Python 기반 에이전트 서비스에서 모델·MCP(Model Context Protocol) 도구 실행 설정과 대화 복원을 개발합니다. 도구 호출과 결과를 연결하고, 승인 대기 뒤 실행을 재개할 때 실행 상태와 현재 권한을 확인합니다.<br>
  <sub>Model and MCP tool-execution settings and conversation restore for a Python agent service, including state and permission checks when execution resumes after an approval wait.</sub>
- **Backend / Platform** — Go·Kotlin 서버와 API Gateway에서 인증·권한, 데이터 저장, 비동기 메시징을 연결합니다. DDD, Clean Architecture, TDD와 이벤트 기반 설계를 활용합니다.<br>
  <sub>Go and Kotlin servers and an API gateway that connect authentication and authorization, storage and asynchronous messaging, using DDD, Clean Architecture, TDD and event-driven design.</sub>

## 🛠️ 사용 기술 · Tech

<p align="center">
  <img src="https://skillicons.dev/icons?i=go,kotlin,py,ts,dart,java,bash&perline=7" alt="Languages"><br>
  <img src="https://skillicons.dev/icons?i=spring,nodejs,flutter,postgres,mysql,mongodb,redis&perline=7" alt="Frameworks and databases"><br>
  <img src="https://skillicons.dev/icons?i=kafka,rabbitmq,gcp,kubernetes,docker,githubactions,grafana&perline=7" alt="Messaging, cloud and ops">
</p>

<details>
<summary>전체 목록 · Full list</summary>

- **언어 · Languages**: Go · Kotlin · Python · TypeScript · Dart · Java · Shell
- **서버·앱 · Server & app**: Spring Boot · Gin · Fiber · Node.js · Flutter · Riverpod
- **데이터·메시징 · Data & messaging**: PostgreSQL · MySQL · MongoDB · Redis · Kafka · RabbitMQ · Qdrant · gRPC
- **클라우드·운영 · Cloud & ops**: Google Cloud · Cloud Run · Kubernetes · Docker · GitHub Actions · k6 · Grafana · Apache Airflow
- **AI·에이전트 · AI & agents**: Claude · Codex · MCP · 임베딩 (embeddings) · 벡터 검색 (vector search) · ONNX

</details>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:4c51bf,100:0e7490&height=100&section=footer" alt="" width="100%">
</p>
