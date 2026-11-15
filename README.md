### Hi, I'm Arsal 👋

Senior software engineer, 10+ years building backends that stay up: Go, Java and Python, distributed systems, reliability.
At work I run an authentication and notification platform handling **~9M logins and ~14M notifications a day at 99.99%**.
Outside work I build **open-source tools for working with AI agents**, in Go, with real results published.

---

#### 🔍 [grasp](https://github.com/arsaljamal/grasp): review what your coding agent did, decision by decision

AI writes code faster than people can review it. grasp shows **what the software does now compared with before** (real outputs, not the agent's summary), walks you through each decision with Approve / Reject, warns you what the change could break, and sends rejections back to the agent. Works with Claude Code sessions and plain pull requests.

<a href="https://github.com/arsaljamal/grasp"><img src="https://github.com/arsaljamal/grasp/raw/main/docs/img/watch.gif" width="640" alt="grasp replaying an agent session as a reel"></a>

`Go` `MCP` `Claude Code hooks` `git worktrees` `single-file web UI`

#### 🚨 [Drill Down Harness](https://github.com/arsaljamal/drill-down-harness): an AI on-call investigator

When a page fires at 3 a.m., it checks the right systems, proposes how to contain the damage, and drills down to the cause. It has to **show evidence before it reports**. Any model (Claude, OpenAI, local via Ollama), tools over MCP, every step traced with OpenTelemetry.

<a href="https://github.com/arsaljamal/drill-down-harness"><img src="https://github.com/arsaljamal/drill-down-harness/raw/main/docs/img/viewer.gif" width="640" alt="An investigation replayed in the Drill Down viewer"></a>

`Go` `AI agents` `MCP` `OpenTelemetry` `Prometheus` `Loki` `Tempo`

#### 🛒 [aisle](https://github.com/arsaljamal/aisle): hybrid product search with RAG, built to be measured and broken

Keyword search (Postgres) plus meaning search (pgvector), merged with Reciprocal Rank Fusion, behind a gRPC API. Scored on **233K human relevance labels**: hybrid reaches **NDCG@10 0.738** vs 0.689 for keyword alone. It has break switches, so the investigator above has real incidents to find.

`Go` `gRPC` `PostgreSQL` `pgvector` `RAG` `Ollama` `Grafana`

---

#### What I work with

- **Languages:** Go · Java · Python · Kotlin
- **Systems:** microservices · gRPC · Kafka · Pub/Sub · dead-letter queues and retries · rate limiting
- **Reliability:** SLOs · Prometheus · Grafana · OpenTelemetry · alerting as code
- **Cloud:** Kubernetes · Terraform · GCP · AWS
- **AI:** agents and harnesses · MCP · RAG · vector search · retrieval evals

#### Elsewhere

[LinkedIn](https://www.linkedin.com/in/arsal-jamal-7858125a) · arsaljamal2348@gmail.com
