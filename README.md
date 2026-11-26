# Rubén Juárez

Software engineer with almost five years of experience building Java and Spring Boot microservices on AWS for large clients in banking, retail and energy. I like working deep in the bones of a system, from how it holds up under load to whether it actually solves the problem it was built for.

Right now I work in a regulated banking environment for a UK bank. I lead vulnerability and obsolescence remediation across Spring Boot and Node.js services, from triage to patched releases. I solve production incidents by correlating metrics, logs and traces. I also maintain my team's AI tooling repo, which includes a plugin that fixes CVEs with minimal upgrades instead of rewrites.

Before that I worked for a global retailer. I rebuilt ticket status logging as an event-driven design, saving 5-6 hours per feature, and built Kafka pipelines that removed data inconsistencies between services.

## What I'm building

**[k0ntrol](https://github.com/rubjpDev/k0ntrol)** is an open-source harness for coding agents. A harness is the code around the model that decides what runs next and checks the work. Version 0.1.0 is [on PyPI](https://pypi.org/project/k0ntrol-cli/). You plan the work with an agent. k0 builds it one ticket at a time, test-first, has it reviewed twice and opens a pull request. A LangGraph workflow, not a supervisor model, decides which agent runs next, and you decide what merges. I keep the design decisions as [ADRs](https://github.com/rubjpDev/k0ntrol/tree/main/docs/adr).

```sh
uv tool install "k0ntrol-cli[openai]"
```

## Other things I've built

- **[claude-sdd-harness](https://github.com/rubjpDev/claude-sdd-harness)**: the spec-driven multi-agent prototype k0ntrol grew out of. An adapted version was used on a client project to standardize delivery.
- **[subtrack](https://github.com/rubjpDev/subtrack)**: an MCP server over a Go API. It exposes seven task-shaped tools instead of mirroring each endpoint, and the MCP layer holds no business logic.
- **[order-matching-engine](https://github.com/rubjpDev/order-matching-engine)**: a limit order book in pure Kotlin, with price-time priority and O(1) cancels through a reverse index.
- **[event-aggregator-service](https://github.com/rubjpDev/event-aggregator-service)**: a Spring Boot service that keeps serving reads while its XML provider is down. It combines a scheduled sync with retries and a Redis cache-aside over PostgreSQL.

## Next

My next step is AI systems that run in production on the same software fundamentals: tests, observability and small, reviewable changes.

Day to day: Java, Spring Boot, Node.js, Kafka, PostgreSQL, Redis, AWS, Kubernetes, OpenShift and Dynatrace. For my own tools: Python and Go. Courses: Anthropic MCP (basic and advanced), Confluent Data Streaming Engineer Foundations.

[LinkedIn](https://www.linkedin.com/in/rubenjpdev) · rubenjpdev@outlook.com
