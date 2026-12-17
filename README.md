### Hi, I'm Arsal 👋

Senior backend engineer, 10+ years in Go, Java and Python, now Rust. By day I run an authentication and notification platform at millions of requests a day. In my own time I build **open-source tools that make AI agents reliable**, on one rule: **prove, don't guess**.

> **Recent results, each one measured**
> - Same 8B model on a laptop, **27% → 60%** on 15 hard agent tasks, by fixing the harness, not the weights
> - Own tokenizer in Rust: **identical** to the official Qwen3 one on 5.2M tokens
> - Own model loader: all **8.19 billion** weights bit-identical to llama.cpp's reader
> - Hybrid search: **NDCG@10 0.738** vs 0.689 keyword-only, on 233K human labels

---

#### 🖐️ [localhand](https://github.com/arsaljamal/localhand): a private AI assistant that learns from you
Runs entirely on your Mac: press ⌥Space and speak. It reads freely, **asks before it changes anything**, and learns from your corrections. I'm building its LLM engine from scratch in Rust, each part proved against a reference.

<a href="https://github.com/arsaljamal/localhand"><img src="https://github.com/arsaljamal/localhand/raw/main/docs/img/pill-asking.png" width="420" alt="localhand asking before it runs a command"></a>

`Rust` `local LLMs` `agents` `evals` `Whisper` `fine-tuning`

#### 🛡️ [repovet](https://github.com/arsaljamal/repovet): check a repo before you use it
`repovet check owner/name` → **use / use with care / avoid**, with file-and-line proof for every alert: vulnerable dependencies, committed secrets, install-time scripts, hidden instructions aimed at AI agents.

`Rust` `security` `supply chain` `MCP`

#### 🔍 [grasp](https://github.com/arsaljamal/grasp): review what your coding agent did, decision by decision
Shows what the software does now versus before (real outputs, not the agent's summary), then Approve / Reject per decision and sends rejections back to the agent.

<a href="https://github.com/arsaljamal/grasp"><img src="https://github.com/arsaljamal/grasp/raw/main/docs/img/watch.gif" width="560" alt="grasp replaying an agent session"></a>

`Go` `MCP` `Claude Code`

#### 🚨 [Drill Down Harness](https://github.com/arsaljamal/drill-down-harness): an AI on-call investigator
When a page fires, it checks the right systems and drills down to the cause, and it has to **show evidence before it reports**. Any model, tools over MCP, every step traced.

`Go` `agents` `MCP` `OpenTelemetry` `SRE`

#### 🛒 [aisle](https://github.com/arsaljamal/aisle): hybrid product search with RAG, built to be measured and broken
Postgres keyword search plus pgvector, merged with Reciprocal Rank Fusion, behind gRPC. It has break switches, so the investigator above has real incidents to find.

`Go` `RAG` `pgvector` `gRPC`

---

**Work with:** Go · Rust · Java · Python · Kotlin · gRPC · Kafka · Kubernetes · Terraform · GCP · AWS · Prometheus · Grafana · OpenTelemetry · agents · MCP · RAG · evals

[LinkedIn](https://www.linkedin.com/in/arsal-jamal-7858125a) · arsaljamal2348@gmail.com
