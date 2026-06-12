# Hey, I'm Rubén 👋

**Backend engineer. 4 years building distributed Java systems at enterprise scale.**
Now pushing into **AI augmented engineering**, multi agent development pipelines, MCP servers and deliberately pivoting my tooling toward **Go & Python**.

I'm looking for end to end ownership where backend decisions shape the product, not just close tickets.

---

## 🔨 Featured work

| Project | What it shows |
|---|---|
| **[subtrack](https://github.com/rubjpDev/subtrack)** | Read + write **MCP server over a Go backend**. The MCP layer stays thin and language-agnostic, all business logic lives in the API and exposes **seven task-shaped tools** instead of a 1:1 endpoint mirror. Constant time API-key auth, money as integer cents, schema only in migrations. <br>`Go (net/http) · pgx · PostgreSQL 16 · FastMCP · Docker` |
| **[claude-sdd-harness](https://github.com/rubjpDev/claude-sdd-harness)** | **Spec driven multi agent harness for Claude Code**: orchestrator → spec_creator → coder → validator, EARS requirements, state on disk instead of the chat, a two lane system to control token cost, and a human approval gate before any code. Forked from Bettatech's subagent example and extended. An adapted version runs in production at my day job. <br>`Claude Code · subagents · hooks · POSIX shell` |
| **[order-matching-engine](https://github.com/rubjpDev/order-matching-engine)** | **Limit order book in pure Kotlin, no frameworks, no I/O.** Price time priority matching, O(1) hot path operations on TreeMap/ArrayDeque, `@JvmInline` value classes for zero allocation semantic types, immutable orders, and a reverse index for O(1) cancels. <br>`Kotlin 2.1 · JVM · algorithms & data structures` |
| **[event-aggregator-service](https://github.com/rubjpDev/event-aggregator-service)** | Backend microservice consuming an **unreliable external XML provider** while guaranteeing zero downtime reads: scheduled sync with retry logic, manual cache-aside on Redis backed by PostgreSQL, decisions documented as ADRs. <br>`Java 25 · Spring Boot 3.5 · Redis · PostgreSQL · Micrometer Tracing · Docker` |

---

## 🧰 Stack

![Java](https://img.shields.io/badge/Java_8--21-437291?style=flat&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot_3-6DB33F?style=flat&logo=springboot&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat&logo=kotlin&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat&logo=go&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-FF4438?style=flat&logo=redis&logoColor=white)
![Apache Kafka](https://img.shields.io/badge/Kafka-231F20?style=flat&logo=apachekafka&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat&logo=mongodb&logoColor=white)

![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat&logo=kubernetes&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat&logo=amazonwebservices&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat&logo=githubactions&logoColor=white)

**Architecture & AI** · Hexagonal Architecture · DDD · Event Driven Architecture · REST API design · MCP · Multi agent orchestration

---

## 📍 Currently

- Deepening **Go & Python** — just shipped `subtrack` v1.0, the first public piece of that pivot.
- **Anthropic certified on MCP** (introductory + advanced courses).
- Writing about backend engineering and AI tooling on [LinkedIn](https://es.linkedin.com/in/rubenjuarezperez9).

---

## 📫 Reach me

[LinkedIn](https://es.linkedin.com/in/rubenjuarezperez9) · rubenjpdev@outlook.com
