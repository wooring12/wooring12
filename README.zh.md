<p align="left">
  <a href="README.md"><img src="https://img.shields.io/badge/English-view-555?style=flat-square" alt="English"></a>
  <a href="README.ko.md"><img src="https://img.shields.io/badge/%ED%95%9C%EA%B5%AD%EC%96%B4-view-555?style=flat-square" alt="한국어"></a>
  <a href="README.zh.md"><img src="https://img.shields.io/badge/%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-selected-1f5fa8?style=flat-square" alt="简体中文"></a>
  <img src="https://komarev.com/ghpvc/?username=wooring12&style=flat-square" alt="Profile Views" />
</p>

# Yurim Oh (`@wooring12`)

**AI Infrastructure Architect & Platform Engineer** — *设计并构建可运维的本地/物理隔离 AI 基础设施架构、统一 LLM 网关、制品与 SBOM 供应链自动化以及以验证为核心的 AI SDLC 平台。*

[Blog](https://wooring12.github.io) · [LinkedIn](https://www.linkedin.com/in/yurim-oh-225001285/)

<p align="center">
  <img src="docs/history-terminal.gif" alt="工程演进终端 — 从模型研究到 AI 基础设施架构" width="100%" />
</p>

---

## Summary

目前在企业一线端到端设计与构建**本地及物理隔离 AI 基础设施架构**。日常核心工作聚焦于开源权重 LLM 推理服务（`vLLM`、`SGLang`、`KServe`）、负责多模型路由与审计观测的**统一 LLM 网关**、离线多格式制品库与 `SBOM`/`CVE` 供应链自动化，以及让编码 Agent 安全修改并验证代码库的 **AI SDLC（LLM DevOps）** 平台。

**回溯历程（Rewind）**，学生阶段我主要深耕 **AI 模型与学术研究**：从数据分析、机器学习、神经网络与生成式视觉模型（`GAN`、`VAE`、`DDPM`）起步，经由自然语言处理与 `Transformer`，在研究生阶段开展了轻量化脑肿瘤 MRI 分割模型（**LAG-UNet**）、知识图谱词元注入 LLM 多跳推理（**KG-LLM**）、法律 **GraphRAG** 以及 **GRPO** 后训练实验。

进入公司后，我的重心从“研究模型本身”转向**“让模型与 Agent 在受监管的物理隔离生产环境中稳定运行的系统架构”**——在 Linux、网络、数据库与安全等传统 IT 根基之上，系统化构建推理基础设施、网关控制面、制品/漏洞供应链与验证驱动的 CI/CD。

### 当前核心工作（AI 基础设施 · 网关 · 供应链 · AI SDLC）

- **AI 基础设施与本地推理架构** — 面向受监管与物理隔离环境设计 GPU/Kubernetes 推理栈（`vLLM`、`SGLang`、`KServe`、GPU Operator）、网络与密钥隔离及可复现的开源权重模型部署。
- **统一 LLM 网关与可观测性** — 构建集中式 LLM 网关层（`LiteLLM` 及自研 Go 网关），实现多模型路由、容错回退、虚拟密钥、配额控制及 Agent 会话/工具调用级审计日志（`agent-console`）。
- **物理隔离制品中心与供应链安全（`SBOM`/`CVE`）** — 运维多格式离线制品库（`Harbor`、`Zot`、`Verdaccio`、Nginx 静态仓）、CycloneDX `SBOM`/`AI-BOM`、`OWASP Dependency-Track` + `Trivy` 漏洞治理以及增量/幂等离线导入流水线。
- **验证优先的 AI SDLC 与 Agent DevOps** — 围绕代码库验证流水线整合调用图影响面分析（`code-impact`）、多 Agent 交叉评审、密钥/隐私泄漏拦截门禁（`gitleaks`）、分级沙箱 QA（`agent-scratch`）与 GitOps（`Jenkins JCasC`、`Argo CD`、`GitLab`/`Forgejo`）。
- **企业知识管道与多 Agent 编排** — 搭建 `PostgreSQL + pgvector`、`Neo4j GraphRAG`、`OpenSearch` 混合检索管道，以及基于 `MCP`、`A2A`、`ACP` 标准的多 Agent 协作基础设施。

### 工程理念

- **架构设计与系统边界重于代码生成速度。** 在 AI 已能快速生成后端、前端、数据库与网关的时代，真正拉开差距的是问题拆解、边界划分、数据流与故障域设计。
- **用网关与验证流水线而非运气来约束系统。** 推理侧依靠网关路由与审计日志，研发交付侧依靠影响面校验、密钥隔离、交叉评审与议题验证证据，从结构上保障可靠性。
- **可运维、可审计的平台重于演示。** 在物理隔离与合规环境中，模型权重、容器镜像、依赖包与发布流水线都必须支持小团队复现与审计。

---

## 经历与教育

- **AI 平台工程师 · 金融行业** *(2026 – 至今)* — 在企业 AX 项目中端到端规划并构建封闭网络 AI 基础设施架构、开源权重 LLM 推理服务、统一 LLM 网关与观测门户、GraphRAG 知识管道、离线制品/SBOM 供应链自动化、GitOps/AI CI·CD、代码安全门禁及 SR 自动研发 Agent 基础设施。
- **研究实习生 · Dareesoft** *(WEMEET 项目)* · **研究实习生 · 韩国农村振兴厅** *(WEMEET 项目)*
- **证书项目** · University of Toronto C-MORE Lab（多伦多大学 C-MORE 实验室）
- **农业 AI 硕士**，全州大学 *(预计 2027 年 2 月毕业)* · **人工智能学士**，全州大学 *(2025)*

---

## 项目

### AI 基础设施 · LLM 服务 · GitOps

| 仓库 | 技术栈 | 解决的问题与架构 |
| :--- | :--- | :--- |
| [**llmservingops**](https://github.com/wooring12/llmservingops) | Python · KServe · vLLM · LiteLLM · Argo CD | 物理隔离环境下的 LLM 推理服务、容器安全校验（漏洞修复/SBOM）与 GitOps CI/CD 部署流水线配置。 |

### 网关 · Agent Harness · 代码评审 · QA

为解决 LLM 与编码 Agent 投入真实生产后的网关观测、安全、评审与 QA 缺口而构建的工具集：

| 仓库 | 技术栈 | 解决的问题与架构 |
| :--- | :--- | :--- |
| [**agent-console**](https://github.com/wooring12/agent-console) | Go · PostgreSQL | 将 LiteLLM 网关请求日志按 Agent 会话与工具调用维度索引可视化，并统一管理虚拟密钥与审计记录的观测门户。 |
| [**harnesser**](https://github.com/wooring12/harnesser) | Go | 单文件 CLI，提供跨 Agent 通用 Harness、无侵入仓库挂载、Argon2id+AES-256-GCM 密钥保险库与脱敏会话历史。 |
| [**code-impact**](https://github.com/wooring12/code-impact) | Go · OpenSearch · SQLite | 结合混合检索与调用图分析代码变更影响面，用于验证 Agent 修改前后代码评审与 QA 安全性的容器化工具。 |
| [**agent-scratch**](https://github.com/wooring12/agent-scratch) | Rust · Axum · React · pgvector | 集成文档入库、混合检索、Agent 循环、沙箱 QA 运行时与监控界面的执行环境。 |
| [**dok3orchestrator**](https://github.com/wooring12/dok3orchestrator) | Go · MCP · A2A · ACP | 通过标准协议桥接 Claude Code、Codex、Antigravity、Hermes 等多 Agent CLI，支持协作研发与交叉评审的编排器 *(fork)*。 |

### 知识管道与开发环境

| 仓库 | 技术栈 | 解决的问题与架构 |
| :--- | :--- | :--- |
| [**rag-pipe**](https://github.com/wooring12/rag-pipe) | Go · PostgreSQL · pgvector | 提供文档解析、分块、向量化入库与向量检索 CLI/API 的轻量 RAG 管道。 |
| [**auto-ontology-local**](https://github.com/wooring12/auto-ontology-local) | Python · Docker | 将 NVIDIA `auto-ontology` 接入本地 SGLang/vLLM 与 PostgreSQL 的补丁及 Compose 配置。 |
| [**ubuntudevsetting**](https://github.com/wooring12/ubuntudevsetting) | Bash · Zsh · Python | 模块化、可复现的 Ubuntu 开发桌面、Zsh、状态栏监控与 macOS 键位自动配置工具。 |
| [**wooring12.github.io**](https://wooring12.github.io) | Hugo · Markdown | 记录深度学习、LLM/RAG、医学 AI、强化学习以及本地 AI 基础设施实践的技术博客。 |

### Rewind：学生阶段模型研究背景

- **LAG-UNet** — 面向资源受限临床环境的自适应门控轻量化脑肿瘤 MRI 分割模型研究。
- **KG-LLM Token Injection** — 将知识图谱嵌入（`TransE`、`RotatE`、`DistMult`）投影至 LLM 词元空间以支持多跳推理。
- **法律 GraphRAG 与 Multi-Hop QA** — 法规判例 SPO 三元组抽取、Neo4j + OpenSearch 混合检索及多跳评测框架。
- **GRPO 后训练实验** — 基于自适应阈值与组构成加权的 LLM 推理后训练对比实验。

---

## 技术栈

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

**AI Infrastructure, Supply Chain & CI/CD**
<p>
  <img src="https://img.shields.io/badge/Kubernetes-161b22?style=flat-square&logo=kubernetes&logoColor=326CE5" alt="Kubernetes" />
  <img src="https://img.shields.io/badge/Docker%20%2F%20Podman-161b22?style=flat-square&logo=podman&logoColor=892CA0" alt="Docker / Podman" />
  <img src="https://img.shields.io/badge/Argo%20CD-161b22?style=flat-square&logo=argo&logoColor=EF7B4D" alt="Argo CD" />
  <img src="https://img.shields.io/badge/Jenkins%20JCasC-161b22?style=flat-square&logo=jenkins&logoColor=D24939" alt="Jenkins JCasC" />
  <img src="https://img.shields.io/badge/GitLab-161b22?style=flat-square&logo=gitlab&logoColor=FC6D26" alt="GitLab" />
  <img src="https://img.shields.io/badge/Forgejo%20%2F%20Gitea-161b22?style=flat-square&logo=gitea&logoColor=609926" alt="Forgejo / Gitea" />
  <img src="https://img.shields.io/badge/Harbor%20%2F%20Zot%20OCI-161b22?style=flat-square&logo=harbor&logoColor=60B932" alt="Harbor / Zot OCI" />
  <img src="https://img.shields.io/badge/Verdaccio%20%2F%20Nginx-161b22?style=flat-square&logo=nginx&logoColor=009639" alt="Verdaccio / Nginx" />
  <img src="https://img.shields.io/badge/Dependency--Track%20%2F%20Trivy-161b22?style=flat-square&logo=owasp&logoColor=F0B429" alt="Dependency-Track / Trivy" />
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

**资格认证：** NVIDIA Fundamentals of Deep Learning · NVIDIA Transformer-Based NLP · Microsoft Certified: Azure AI Fundamentals · Azure Data Fundamentals
