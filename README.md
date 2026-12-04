<p align="left">
  <a href="README.md"><img src="https://img.shields.io/badge/English-selected-1f5fa8?style=flat-square" alt="English"></a>
  <a href="README.ko.md"><img src="https://img.shields.io/badge/%ED%95%9C%EA%B5%AD%EC%96%B4-view-555?style=flat-square" alt="한국어"></a>
  <a href="README.zh.md"><img src="https://img.shields.io/badge/%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-view-555?style=flat-square" alt="简体中文"></a>
  <img src="https://komarev.com/ghpvc/?username=wooring12&style=flat-square" alt="Profile Views" />
</p>

# Yurim Oh (`@wooring12`)

**AI Platform & LLM DevOps Engineer** — *Designing operable on-premise LLM infrastructure and end-to-end Agentic SDLC tooling across CI/CD, security, review, QA, and issue governance.*

[Blog](https://wooring12.github.io) · [LinkedIn](https://www.linkedin.com/in/yurim-oh-225001285/)

---

## Summary

I started from data analysis, machine learning, neural networks, and autoregressive/generative image models (GAN, VAE, DDPM), then moved through NLP and Transformers into graduate research on lightweight vision models and knowledge-augmented LLMs. Today, I build **on-premise AI infrastructure and enterprise AX agents**, while strengthening traditional IT fundamentals—OS, networking, databases, security, and CI/CD—to run those systems in production.

My primary focus is **LLM DevOps and Agentic SDLC**: connecting open-weight model serving with AI-assisted CI/CD, automated code security gates, multi-agent code review, QA verification loops, and issue-driven engineering governance.

### How I Think About Engineering

- **Architecture and problem framing over raw code generation.** When anyone can vibe-code a backend, frontend, database, or gateway with AI, generating code fast is no longer a differentiator. Defining system boundaries, failure modes, and data flows is what makes software hold up.
- **Control agents with tooling, not hope.** Managing coding agents well means engineering the guardrails around them—shared harnesses, secret isolation, call-graph impact checks, cross-agent code review, and sandboxed QA—so changes are verified before merge.
- **Close the loop across CI/CD, security, and issue tracking.** AI-written code only scales when paired with automated secret/leak scanning, SBOM & vulnerability patching, evidence-backed QA, and issue trackers where no ticket closes without reproducible verification.
- **Operable platforms over demos.** In regulated, air-gapped environments, every model weight, container image, and pipeline must stay auditable, observable, and reproducible by a small team.

### LLM DevOps & Agentic SDLC Focus

- **Model Serving & Supply Chain** — Air-gapped open-weight model intake (`vLLM`, `SGLang`, `KServe`), container vulnerability patching, `SBOM` / `AI-BOM` (CycloneDX), and GPU Operator ops.
- **AI CI/CD & GitOps** — `Jenkins (JCasC)`, `Argo CD`, `GitLab`, `Harbor`, and service-request/issue-driven automated coding-to-deployment workflows.
- **Code Security & Leak Gates** — Automated pre-commit & CI secret/PII/path leak scanning (`gitleaks`, fail-closed bundle checks), encrypted secret vaults, and least-privilege access control.
- **Agent Code Review & QA Automation** — Cross-agent code review, call-graph blast-radius checks (`code-impact`), staged smoke → integration → sandbox QA, and LLM-as-a-Judge evaluation harnesses.
- **Issue Governance & Observability** — Issue-linked commits and verification evidence tracking on self-hosted Git (`GitLab`/`Gitea`), paired with LLM gateway routing and session/tool-call audit logs (`agent-console`).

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

- **LLM Serving & Gateway:** `vLLM` · `SGLang` · `LiteLLM` · `KServe` · Quantization · OpenAI-compatible APIs
- **Agentic Engineering:** `MCP` · `A2A` · `ACP` · `LangGraph` · Claude Code · Codex CLI · Antigravity CLI · Tool Calling / Structured Output
- **AI CI/CD, Security & QA:** `Kubernetes` · `GPU Operator` · `Docker` · `Argo CD` · `Jenkins (JCasC)` · `GitLab` · `Gitea` · `Harbor` · `gitleaks` · `SBOM (CycloneDX)` · Sandboxed QA · LLM-as-a-Judge · Air-gapped Ops
- **Knowledge & Data:** `PostgreSQL` · `pgvector` · `Neo4j` · `OpenSearch` · `Redis` · `SQLite` · Hybrid Retrieval · GraphRAG
- **Languages & ML Core:** `Go` · `Python` · `Rust` · `TypeScript` · `Bash` · `SQL` · `PyTorch` · `Transformers` · `PEFT/LoRA` · `U-Net` · Generative Models (GAN/VAE/DDPM)

---

**Certifications:** NVIDIA Fundamentals of Deep Learning · NVIDIA Transformer-Based NLP · Microsoft Certified: Azure AI Fundamentals · Azure Data Fundamentals
