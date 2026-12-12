<!--
  GitHub Profile README for @meghrazchi
  Aligned with https://meghrazchi.com
-->

<div align="center">

<a href="https://meghrazchi.com">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/logo/logo-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/logo/logo-light.svg" />
    <img src="./assets/logo/logo-light.svg" alt="Behzad Meghrazchi Logo" width="76" height="76" />
  </picture>
</a>

# Behzad Meghrazchi

### Senior Backend Engineer & AI Platform Engineer

**Building scalable distributed systems, cloud-native platforms, and production AI / MCP tools.**  
10+ years of experience · Based in Munich, Germany (EU Remote)

<p>
  <a href="https://meghrazchi.com">
    <img src="https://img.shields.io/badge/Portfolio-meghrazchi.com-0F172A?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio" />
  </a>
  <a href="https://www.linkedin.com/in/behzad-meghrazchi/">
    <img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="https://meghrazchi.com/#contact">
    <img src="https://img.shields.io/badge/Contact-Get%20in%20Touch-16A34A?style=for-the-badge&logo=maildotru&logoColor=white" alt="Contact" />
  </a>
</p>

`2M+ Users Supported` &nbsp;·&nbsp; `120k+ Peak RPS` &nbsp;·&nbsp; `40% Latency Reduction` &nbsp;·&nbsp; `99.995% Availability`

</div>

---

> **Build for reliability. Engineer for scale. Adopt AI with purpose.**  
> I design backend systems that stay **boring where reliability matters** and become **experimental where AI creates durable advantage**.

---

## 🚀 Open-Source Apps & Tools

I build open-source developer tools, local-first Rust desktop/CLI apps with native **Model Context Protocol (MCP)** servers, and self-hosted AI platforms.

### Flagship & GitHub Projects

| Project | What It Does | Stack | Links |
| :--- | :--- | :--- | :--- |
| **[Rudix](https://github.com/meghrazchi/rudix)** | **Self-hosted & air-gapped RAG platform** for AI document Q&A and enterprise knowledge search. Connects Google Drive, Notion, Confluence & PDFs with citations, confidence scores, RBAC, Langfuse observability, Slack/Teams bots, and a native MCP server. Works with OpenAI or local LLMs (Ollama, vLLM). | `Python` `FastAPI` `Next.js` `Qdrant` `Celery` `MCP` | [Website](https://getrudix.com) · [Repo](https://github.com/meghrazchi/rudix) |
| **[Concord](https://github.com/meghrazchi/concord)** | **Unified email infrastructure platform** for transactional APIs, SMTP relay, business inboxes, automated DNS, and safe AI agent access. Built around a single zero-trust Go Mail Core with ConnectRPC, PostgreSQL RLS, NATS JetStream, OAuth 2.1, and a native MCP & tool-calling gateway. | `Go` `ConnectRPC` `PostgreSQL` `NATS` `Kubernetes` `MCP` | [Repo](https://github.com/meghrazchi/concord) |
| **[Luigi](https://github.com/meghrazchi/luigi)** | **Penetration testing & defensive security platform** for AI/LLM apps and systems. Runs safe, massively parallel probes (prompt injection, RAG/MCP poisoning, data leakage) in disposable Firecracker microVMs or scoped live targets with 458 defensive plans, PostgreSQL audit logs, statistical verdicts, CLI, desktop UI, and a native MCP server. | `Rust` `PostgreSQL` `Firecracker` `AI Security` `CLI` `MCP` | [Repo](https://github.com/meghrazchi/luigi) |
| **[Wandel](https://github.com/meghrazchi/wandel)** | **100% offline, hardware-accelerated media converter** for images, video, audio, and PDFs across macOS, Windows, and Linux. SIMD + Rayon parallelism, GPU acceleration (VideoToolbox, NVIDIA, Intel, AMD), Tauri desktop app, headless CLI, and sandboxed MCP server. | `Rust` `TypeScript` `Tauri` `FFmpeg` `CLI` `MCP` | [Repo](https://github.com/meghrazchi/wandel) |
| **[Fossil](https://github.com/meghrazchi/fossil)** | **Fast, lightweight disk space analyzer & visual storage cleaner** for macOS, Windows, and Linux. Rust core with arena memory model, all-core parallel scanning, Tauri + Svelte desktop app, standalone CLI, and native MCP server for AI agents. | `Rust` `Tauri` `Svelte` `CLI` `MCP` | [Repo](https://github.com/meghrazchi/fossil) |

### More Open-Source Projects

- **[Word Ladder](https://gitlab.com/benza-group/word-ladder)**: Offline-ready AI vocabulary learning platform with spaced repetition flashcards, `pgvector` semantic search, and AI conversation practice (`NestJS` · `React` · `PostgreSQL` · `pgvector`)
- **[BillPilot](https://gitlab.com/benza-group/bill-pilot)**: Multi-tenant financial operations platform for accounts, monthly budgets, recurring invoices, Auth0 RBAC, and AI receipt extraction (`Spring Boot` · `Kotlin` · `Angular` · `PostgreSQL`)

---

## 🎯 What I Focus On

- **Distributed Systems & Backend Architecture**: Decomposing legacy monoliths, designing event-driven microservices (Kafka, RabbitMQ, NATS), and hardening APIs with OAuth2/OIDC and Open Policy Agent (OPA).
- **Production AI, RAG & MCP Engineering**: Citation-grounded RAG pipelines, evals, Langfuse observability, and native Model Context Protocol (MCP) servers that give AI agents safe, local tool access.
- **High-Performance Systems**: Memory-efficient, multi-core systems in Rust and Go, database query tuning, and data-driven p99 latency optimization.
- **Cloud-Native Infrastructure & Leadership**: Kubernetes, Terraform, Helm, AWS/GCP, multi-tenant isolation, and setting engineering standards for reliable delivery.

---

## ⚙️ Core Tech Stack

| Domain | Technologies |
| :--- | :--- |
| **Languages & Runtimes** | Rust · Go · TypeScript · Python · Java / Kotlin · Node.js |
| **Backend, APIs & Apps** | gRPC / ConnectRPC · Protobuf (Buf) · FastAPI · NestJS · Tauri · Next.js · Svelte |
| **AI, Security & Agents** | Model Context Protocol (MCP) · RAG Architecture · AI Red Teaming & Evals · Embeddings & Vector Search · Langfuse · OpenAI / Anthropic · Ollama / vLLM |
| **Cloud, Sandbox & Infra** | AWS · GCP · Kubernetes · Firecracker · Docker · Terraform / OpenTofu · Helm · Argo CD · GitHub Actions / GitLab CI |
| **Data & Messaging** | PostgreSQL (RLS / pgvector) · Qdrant · Redis / Valkey · NATS JetStream · Apache Kafka · RabbitMQ · MongoDB · Milvus · MQTT |
| **Zero-Trust & Observability** | Open Policy Agent (OPA) · OAuth 2.1 / OIDC · Keycloak · Cilium / Istio · OpenTelemetry · Prometheus · Grafana · Datadog |

---

## 🧑‍💻 Experience Highlights

| Period | Role & Company | Key Impact |
| :--- | :--- | :--- |
| **2025 – Present** | **Senior Backend Developer** · Arculus GmbH | End-to-end LLM/RAG features, **40% latency reduction**, centralized OPA authorization, Kubernetes & Helm scalability. |
| **2024 – 2025** | **Senior Backend Developer** · E.ON Digital Technology | Led AWS CDK API facade across 3 accounts, multi-tenant Auth0 integration, TDD, and New Relic observability (**-15% MTTR**). |
| **2022 – 2024** | **Technical Lead / Senior Backend Expert** · ONCARE GmbH | Healthcare backend architecture, query & caching optimization, and migration to typed NestJS/TypeScript services & CI/CD. |
| **2020 – 2022** | **Senior Backend Developer (Team Lead)** · Rahyab Telecom | Scaled telecom OSS/EMS/NMS platforms for **2M+ users**; re-architected monitoring in Go (**10× faster**); Elasticsearch k-NN semantic search. |

> Full career history (10+ years): [meghrazchi.com/experience](https://meghrazchi.com/experience/)

---

<details>
<summary><strong>📊 GitHub Activity & Stats</strong></summary>
<br />

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats-fast.vercel.app/api?username=meghrazchi&show_icons=true&theme=transparent&title_color=60A5FA&text_color=E5E7EB&icon_color=60A5FA&hide_border=false&border_color=334155&rank_icon=github" />
    <source media="(prefers-color-scheme: light)" srcset="https://github-readme-stats-fast.vercel.app/api?username=meghrazchi&show_icons=true&theme=transparent&title_color=0F172A&text_color=334155&icon_color=2563EB&hide_border=false&border_color=CBD5E1&rank_icon=github" />
    <img height="165" alt="GitHub stats" src="https://github-readme-stats-fast.vercel.app/api?username=meghrazchi&show_icons=true&theme=transparent&title_color=0F172A&text_color=334155&icon_color=2563EB&hide_border=false&border_color=CBD5E1&rank_icon=github" />
  </picture>
  &nbsp;
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-streak-stats.herokuapp.com/?user=meghrazchi&background=00000000&border=334155&ring=60A5FA&fire=60A5FA&currStreakLabel=60A5FA&sideLabels=E5E7EB&currStreakNum=F8FAFC&sideNums=F8FAFC&dates=94A3B8" />
    <source media="(prefers-color-scheme: light)" srcset="https://github-readme-streak-stats.herokuapp.com/?user=meghrazchi&background=00000000&border=CBD5E1&ring=2563EB&fire=2563EB&currStreakLabel=2563EB&sideLabels=334155&currStreakNum=0F172A&sideNums=0F172A&dates=64748B" />
    <img height="165" alt="GitHub streak" src="https://github-readme-streak-stats.herokuapp.com/?user=meghrazchi&background=00000000&border=CBD5E1&ring=2563EB&fire=2563EB&currStreakLabel=2563EB&sideLabels=334155&currStreakNum=0F172A&sideNums=0F172A&dates=64748B" />
  </picture>
</div>

</details>

---

## 📡 Let's Build Something

Available for **Senior / Lead architectural consulting**, **high-throughput distributed backends**, and **enterprise LLM / RAG / MCP platforms**.

<div align="center">
  <a href="https://meghrazchi.com">
    <img src="https://img.shields.io/badge/Portfolio-meghrazchi.com-0F172A?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio" />
  </a>
  <a href="https://www.linkedin.com/in/behzad-meghrazchi/">
    <img src="https://img.shields.io/badge/LinkedIn-Behzad%20Meghrazchi-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="https://meghrazchi.com/#contact">
    <img src="https://img.shields.io/badge/Get%20in%20Touch-Contact%20Me-16A34A?style=for-the-badge&logo=maildotru&logoColor=white" alt="Contact" />
  </a>
</div>
