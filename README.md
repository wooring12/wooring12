<p align="left">
  <a href="README.md"><img src="https://img.shields.io/badge/English-selected-1f5fa8?style=flat-square" alt="English"></a>
  <a href="README.ko.md"><img src="https://img.shields.io/badge/%ED%95%9C%EA%B5%AD%EC%96%B4-view-555?style=flat-square" alt="한국어"></a>
  <a href="README.zh.md"><img src="https://img.shields.io/badge/%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-view-555?style=flat-square" alt="简体中文"></a>
  <img src="https://komarev.com/ghpvc/?username=wooring12&style=flat-square" alt="Profile Views" />
</p>

# Yurim Oh (`@wooring12`)

**AI Platform & LLM DevOps Engineer** — *Designing operable on-premise LLM infrastructure and building DevOps around codebase verification pipelines so AI agents can modify and verify software reliably.*

[Blog](https://wooring12.github.io) · [LinkedIn](https://www.linkedin.com/in/yurim-oh-225001285/)

<p align="center">
  <img src="docs/history-terminal.gif" alt="Engineering Journey Terminal — From ML Foundations to LLM DevOps" width="100%" />
</p>

---

## Summary

I started from data analysis, machine learning, neural networks, and autoregressive/generative image models (GAN, VAE, DDPM), then moved through NLP and Transformers into graduate research on lightweight vision models and knowledge-augmented LLMs. Today, I build **on-premise AI infrastructure and enterprise AX agents**, while strengthening traditional IT fundamentals—OS, networking, databases, security, and CI/CD—to run those systems in production.

My primary focus is **LLM DevOps and AI SDLC**: rather than simply adopting Git or CI/CD tools, I **build DevOps around codebase verification pipelines** so coding agents can navigate repositories, make safe changes, and prove every edit through automated security gates, code review, QA loops, and issue-backed evidence.

### How I Think About Engineering

- **Architecture and problem framing over raw code generation.** When anyone can vibe-code a backend, frontend, database, or gateway with AI, generating code fast is no longer a differentiator. Defining system boundaries, failure modes, and data flows is what makes software hold up.
- **Design DevOps around codebase verification for agents.** In an AI SDLC, DevOps is not just a checklist of tools—it is the verification pipeline that lets agents touch a real codebase safely. Every change flows through call-graph impact checks, leak/security gates, staged sandbox QA, and reproducible GitOps delivery.
- **Control agents with tooling, not hope.** Managing coding agents well means engineering the guardrails around them—shared harnesses, secret isolation, cross-agent code review, and issue tracking where no ticket closes without reproducible verification evidence.
- **Operable platforms over demos.** In regulated, air-gapped environments, every model weight, container image, and pipeline must stay auditable, observable, and reproducible by a small team.

### LLM DevOps & AI SDLC Focus

- **Verification-First AI CI/CD** — Building CI/CD and GitOps pipelines anchored on codebase verification so agent-authored changes pass impact analysis, security checks, and automated tests before deployment (`Jenkins JCasC`, `Argo CD`, `Harbor`).
- **Agent Code Review & Staged QA** — Structuring multi-agent cross-review, call-graph blast-radius checks (`code-impact`), smoke → integration → sandboxed QA (`agent-scratch`), and LLM-as-a-Judge regression harnesses.
- **Code Security & Leak Gates** — Enforcing fail-closed pre-commit and CI gates against secrets, PII, and internal path leaks (`gitleaks`), backed by encrypted secret vaults and least-privilege isolation.
- **Issue-Driven Verification & Observability** — Linking issues, commits, and reproducible verification evidence across self-hosted Git (`GitLab`/`Gitea`), paired with unified LLM gateway routing and session/tool-call audit logs (`agent-console`).
- **Air-Gapped Serving & Supply Chain** — Operating on-premise open-weight serving (`vLLM`, `SGLang`, `KServe`, GPU Operator) with CVE-patched containers and `SBOM` / `AI-BOM` (CycloneDX) tracking.

---

## Experience & Education

- **AI Platform Engineer · Financial Sector** *(2026 – Present)* — Planning and building an air-gapped enterprise LLM environment end to end: open-weight serving, GraphRAG knowledge pipelines, LLM gateway, GitOps/AI CI·CD, code security gates, automated review/QA workflows, and SR-to-deployment coding agents.
- **Research Intern · Dareesoft** *(WEMEET Program)* · **Research Intern · Rural Development Administration** *(WEMEET Program)*
- **Certificate Program** · University of Toronto C-MORE Lab
- **M.S. in Agro AI**, Jeonju University *(Expected Feb 2027)* · **B.S. in Artificial Intelligence**, Jeonju University *(2025)*

---

## Projects

### LLM Serving & GitOps

| Repository | Stack | Problem & Architecture |
| :--- | :--- | :--- |
| [**llmservingops**](https://github.com/wooring12/llmservingops) | Python · KServe · vLLM · LiteLLM · Argo CD | Air-gapped LLM inference serving, container security verification (vulnerability patching/SBOM), and GitOps CI/CD deployment configurations. |

### Agent Harness, Code Review, QA & Observability

Tools built to solve reliability, security, verification, and governance gaps when operating coding agents across real repositories:

| Repository | Stack | Problem & Architecture |
| :--- | :--- | :--- |
| [**harnesser**](https://github.com/wooring12/harnesser) | Go | Single-binary CLI for portable multi-agent harnesses, stealth repo attachment, Argon2id+AES-256-GCM secret vault, and scrubbed session history. |
| [**code-impact**](https://github.com/wooring12/code-impact) | Go · OpenSearch · SQLite | Containerized review & QA verification tool combining hybrid search and call-graph analysis to measure blast radius before/after agent edits. |
| [**agent-console**](https://github.com/wooring12/agent-console) | Go · PostgreSQL | Observability portal that indexes LiteLLM request logs by agent session and tool call, with virtual key management and audit visibility. |
| [**agent-scratch**](https://github.com/wooring12/agent-scratch) | Rust · Axum · React · pgvector | Integrated execution environment combining document ingestion, hybrid search, agent loop, sandboxed QA runtime, and control UI. |
| [**dok3orchestrator**](https://github.com/wooring12/dok3orchestrator) | Go · MCP · A2A · ACP | Zero-dependency orchestrator bridging multi-agent CLIs (Claude Code, Codex, Antigravity, Hermes) for collaborative coding and cross-review *(fork)*. |

### Knowledge Pipelines & Dev Environment

| Repository | Stack | Problem & Architecture |
| :--- | :--- | :--- |
| [**rag-pipe**](https://github.com/wooring12/rag-pipe) | Go · PostgreSQL · pgvector | Lightweight RAG pipeline providing document parsing, chunking, embedding, ingestion, and vector search via CLI and HTTP API. |
| [**auto-ontology-local**](https://github.com/wooring12/auto-ontology-local) | Python · Docker | Patches and Compose overrides to run NVIDIA `auto-ontology` against local SGLang/vLLM endpoints and PostgreSQL. |
| [**ubuntudevsetting**](https://github.com/wooring12/ubuntudevsetting) | Bash · Zsh · Python | Modular reproducible Ubuntu workstation setup (GNOME, Zsh, top-bar system monitor, macOS key-mapping, document viewer). |
| [**wooring12.github.io**](https://wooring12.github.io) | Jekyll · Markdown | Technical notes on deep learning, LLM/RAG, computer vision, medical AI, reinforcement learning, and core ML. |

### Selected Research Background

- **LAG-UNet** — Adaptive-gating lightweight U-Net for brain tumor MRI segmentation under resource-constrained clinical environments.
- **KG-LLM Token Injection** — Projecting knowledge graph embeddings (`TransE`, `RotatE`, `DistMult`) into LLM token space for structured multi-hop reasoning.
- **Legal GraphRAG & Multi-Hop QA** — Statutory/precedent SPO triple extraction, Neo4j + OpenSearch hybrid retrieval, and multi-hop evaluation harness.
- **GRPO Post-Training** — Reasoning post-training experiments with adaptive thresholds and group-composition weighting over vanilla GRPO.

---

## Tech Stack

**LLM Serving & Gateway**
<p>
  <img src="https://img.shields.io/badge/vLLM-161b22?style=flat-square&logo=nvidia&logoColor=76B900" alt="vLLM" />
  <img src="https://img.shields.io/badge/SGLang-161b22?style=flat-square&logo=nvidia&logoColor=76B900" alt="SGLang" />
  <img src="https://img.shields.io/badge/KServe-161b22?style=flat-square&logo=kubernetes&logoColor=326CE5" alt="KServe" />
  <img src="https://img.shields.io/badge/LiteLLM%20Gateway-161b22?style=flat-square&logo=huggingface&logoColor=FFD21E" alt="LiteLLM Gateway" />
  <img src="https://img.shields.io/badge/GPU%20Operator-161b22?style=flat-square&logo=nvidia&logoColor=76B900" alt="GPU Operator" />
</p>

**Agentic Engineering & Orchestration**
<p>
  <img src="https://img.shields.io/badge/MCP-161b22?style=flat-square&logo=modelcontextprotocol&logoColor=58A6FF" alt="MCP" />
  <img src="https://img.shields.io/badge/LangGraph-161b22?style=flat-square&logo=langgraph&logoColor=3FB950" alt="LangGraph" />
  <img src="https://img.shields.io/badge/LangChain-161b22?style=flat-square&logo=langchain&logoColor=3FB950" alt="LangChain" />
  <img src="https://img.shields.io/badge/Claude%20Code-161b22?style=flat-square&logo=anthropic&logoColor=D97757" alt="Claude Code" />
  <img src="https://img.shields.io/badge/A2A%20%2F%20ACP-161b22?style=flat-square&logo=modelcontextprotocol&logoColor=A78BFA" alt="A2A / ACP" />
  <img src="https://img.shields.io/badge/Codex%20%2F%20Antigravity%20CLI-161b22?style=flat-square&logo=gnubash&logoColor=4EAA25" alt="Codex / Antigravity CLI" />
</p>

**AI CI/CD, Security & Infrastructure**
<p>
  <img src="https://img.shields.io/badge/Kubernetes-161b22?style=flat-square&logo=kubernetes&logoColor=326CE5" alt="Kubernetes" />
  <img src="https://img.shields.io/badge/Docker-161b22?style=flat-square&logo=docker&logoColor=2496ED" alt="Docker" />
  <img src="https://img.shields.io/badge/Argo%20CD-161b22?style=flat-square&logo=argo&logoColor=EF7B4D" alt="Argo CD" />
  <img src="https://img.shields.io/badge/Jenkins%20JCasC-161b22?style=flat-square&logo=jenkins&logoColor=D24939" alt="Jenkins JCasC" />
  <img src="https://img.shields.io/badge/GitLab-161b22?style=flat-square&logo=gitlab&logoColor=FC6D26" alt="GitLab" />
  <img src="https://img.shields.io/badge/Gitea-161b22?style=flat-square&logo=gitea&logoColor=609926" alt="Gitea" />
  <img src="https://img.shields.io/badge/Harbor-161b22?style=flat-square&logo=harbor&logoColor=60B932" alt="Harbor" />
  <img src="https://img.shields.io/badge/Nginx-161b22?style=flat-square&logo=nginx&logoColor=009639" alt="Nginx" />
  <img src="https://img.shields.io/badge/Linux-161b22?style=flat-square&logo=linux&logoColor=FCC624" alt="Linux" />
  <img src="https://img.shields.io/badge/gitleaks%20%2F%20CycloneDX%20SBOM-161b22?style=flat-square&logo=linux&logoColor=F0B429" alt="gitleaks / CycloneDX SBOM" />
</p>

**Knowledge, Search & Data**
<p>
  <img src="https://img.shields.io/badge/PostgreSQL%20%2B%20pgvector-161b22?style=flat-square&logo=postgresql&logoColor=4169E1" alt="PostgreSQL + pgvector" />
  <img src="https://img.shields.io/badge/Neo4j%20GraphRAG-161b22?style=flat-square&logo=neo4j&logoColor=4581C3" alt="Neo4j GraphRAG" />
  <img src="https://img.shields.io/badge/OpenSearch-161b22?style=flat-square&logo=opensearch&logoColor=005EB8" alt="OpenSearch" />
  <img src="https://img.shields.io/badge/Redis-161b22?style=flat-square&logo=redis&logoColor=DC382D" alt="Redis" />
  <img src="https://img.shields.io/badge/SQLite-161b22?style=flat-square&logo=sqlite&logoColor=66B2FF" alt="SQLite" />
</p>

**Languages & ML Foundations**
<p>
  <img src="https://img.shields.io/badge/Go-161b22?style=flat-square&logo=go&logoColor=00ADD8" alt="Go" />
  <img src="https://img.shields.io/badge/Python-161b22?style=flat-square&logo=python&logoColor=3776AB" alt="Python" />
  <img src="https://img.shields.io/badge/Rust-161b22?style=flat-square&logo=rust&logoColor=DEA584" alt="Rust" />
  <img src="https://img.shields.io/badge/TypeScript-161b22?style=flat-square&logo=typescript&logoColor=3178C6" alt="TypeScript" />
  <img src="https://img.shields.io/badge/React-161b22?style=flat-square&logo=react&logoColor=61DAFB" alt="React" />
  <img src="https://img.shields.io/badge/Bash-161b22?style=flat-square&logo=gnubash&logoColor=4EAA25" alt="Bash" />
  <img src="https://img.shields.io/badge/PyTorch-161b22?style=flat-square&logo=pytorch&logoColor=EE4C2C" alt="PyTorch" />
  <img src="https://img.shields.io/badge/Transformers%20%2F%20PEFT-161b22?style=flat-square&logo=huggingface&logoColor=FFD21E" alt="Transformers / PEFT" />
</p>

---

**Certifications:** NVIDIA Fundamentals of Deep Learning · NVIDIA Transformer-Based NLP · Microsoft Certified: Azure AI Fundamentals · Azure Data Fundamentals
