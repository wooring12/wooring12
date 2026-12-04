<p align="left">
  <a href="README.md"><img src="https://img.shields.io/badge/English-view-555?style=flat-square" alt="English"></a>
  <a href="README.ko.md"><img src="https://img.shields.io/badge/%ED%95%9C%EA%B5%AD%EC%96%B4-view-555?style=flat-square" alt="한국어"></a>
  <a href="README.zh.md"><img src="https://img.shields.io/badge/%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-selected-1f5fa8?style=flat-square" alt="简体中文"></a>
  <img src="https://komarev.com/ghpvc/?username=wooring12&style=flat-square" alt="Profile Views" />
</p>

# Yurim Oh (`@wooring12`)

**AI Platform & LLM DevOps Engineer** — *设计可运维的本地 LLM 基础设施，并以代码库验证流水线为核心构建 DevOps，让 AI Agent 在 AI SDLC 中稳定操作并验证代码。*

[Blog](https://wooring12.github.io) · [LinkedIn](https://www.linkedin.com/in/yurim-oh-225001285/)

<p align="center">
  <img src="docs/history-terminal.gif" alt="工程演进终端 — 从 ML 基础到 LLM DevOps" width="100%" />
</p>

---

## Summary

我从数据分析、机器学习、神经网络与图像自回归/生成模型（GAN、VAE、DDPM）起步，经由自然语言处理与 Transformer 深入研究生阶段的轻量化医学影像分割与知识增强 LLM 研究。目前在企业一线负责**本地/物理隔离 AI 基础设施与 AX Agent 开发**，同时系统夯实操作系统、网络、数据库、安全与 CI/CD 等传统 IT 根基。

当前最核心的方向是 **LLM DevOps 与 AI SDLC**：并非简单堆砌 Git 或 CI/CD 工具，而是**以代码库验证流水线为基准构建 DevOps**，让编码 Agent 能够准确理解仓库、安全修改，并通过自动化安全门禁、代码评审、QA 闭环与议题验证证据来证明每一次变更。

### 工程理念

- **架构设计与问题拆解重于代码生成速度。** 在 AI 辅助编程已能快速生成后端、前端、数据库与网关的时代，单纯“写出来”不再构成壁垒；真正决定系统生命力的是问题定义、边界划分与数据流设计。
- **以代码库验证流水线为基准构建 DevOps。** 在 AI SDLC 中，DevOps 不是工具清单，而是让 Agent 安全修改真实代码库的验证体系：每次变更都必须经过调用图影响面分析、安全泄漏门禁、分级沙箱 QA 与可复现的 GitOps 发布。
- **用工具与验证证据约束 Agent。** 通过统一 Harness、密钥隔离、多 Agent 交叉代码评审，以及“无复现验证证据不关闭”的议题治理，从结构上保障 Agent 产出的可靠性。
- **可运维的平台重于演示。** 在受监管的物理隔离环境中，模型权重、容器镜像与部署流水线都必须支持小团队可复现、可观测与可审计的运维。

### LLM DevOps & AI SDLC 核心范围

- **以代码库验证为核心的 AI CI/CD** — 围绕代码库验证流水线搭建 CI/CD 与 GitOps，确保 Agent 修改通过影响面分析、安全门禁与自动测试后才进入发布（`Jenkins JCasC`、`Argo CD`、`Harbor`）。
- **Agent 代码评审与分级 QA 闭环** — 构建多 Agent 交叉代码评审、调用图影响面校验（`code-impact`）、冒烟 → 集成 → 沙箱 QA（`agent-scratch`）与 LLM-as-a-Judge 回归评测。
- **代码安全检查与泄漏门禁** — 在提交与打包前以 Fail-Closed 门禁拦截密钥、隐私与本地路径泄漏（`gitleaks`），并配套加密密钥保险库与最小权限隔离。
- **议题验证治理与可观测性** — 在自建 Git（`GitLab`/`Gitea`）中绑定议题、提交与验证证据，并结合统一 LLM 网关路由及会话/工具调用级审计日志（`agent-console`）。
- **物理隔离模型服务与供应链安全** — 运维本地开源权重模型服务（`vLLM`、`SGLang`、`KServe`、GPU Operator）、镜像漏洞修复及 `SBOM`/`AI-BOM`（CycloneDX）追踪。

---

## 经历与教育

- **AI 平台工程师 · 金融行业** *(2026 – 至今)* — 在企业 AX 项目中端到端规划并构建封闭网络 LLM 推理服务、GraphRAG 知识管道、LLM 网关、GitOps/AI CI·CD、代码安全门禁、自动评审/QA 流程与 SR 自动研发 Agent 基础设施。
- **研究实习生 · Dareesoft** *(WEMEET 项目)* · **研究实习生 · 韩国农村振兴厅** *(WEMEET 项目)*
- **证书项目** · University of Toronto C-MORE Lab（多伦多大学 C-MORE 实验室）
- **农业 AI 硕士**，全州大学 *(预计 2027 年 2 月毕业)* · **人工智能学士**，全州大学 *(2025)*

---

## 项目

### LLM 服务与 GitOps

| 仓库 | 技术栈 | 解决的问题与架构 |
| :--- | :--- | :--- |
| [**llmservingops**](https://github.com/wooring12/llmservingops) | Python · KServe · vLLM · LiteLLM · Argo CD | 物理隔离环境下的 LLM 推理服务、容器安全校验（漏洞修复/SBOM）与 GitOps CI/CD 部署流水线配置。 |

### Agent Harness · 代码评审 · QA 与观测工具

为解决 Agent 投入真实研发运维后的安全、评审、QA 与可观测性缺口而构建的工具集：

| 仓库 | 技术栈 | 解决的问题与架构 |
| :--- | :--- | :--- |
| [**harnesser**](https://github.com/wooring12/harnesser) | Go | 单文件 CLI，提供跨 Agent 通用 Harness、无侵入仓库挂载、Argon2id+AES-256-GCM 密钥保险库与脱敏会话历史。 |
| [**code-impact**](https://github.com/wooring12/code-impact) | Go · OpenSearch · SQLite | 结合混合检索与调用图分析代码变更影响面，用于验证 Agent 修改前后代码评审与 QA 安全性的容器化工具。 |
| [**agent-console**](https://github.com/wooring12/agent-console) | Go · PostgreSQL | 将 LiteLLM 请求日志按 Agent 会话与工具调用维度索引可视化，并统一管理虚拟密钥与审计记录的观测门户。 |
| [**agent-scratch**](https://github.com/wooring12/agent-scratch) | Rust · Axum · React · pgvector | 集成文档入库、混合检索、Agent 循环、沙箱 QA 运行时与监控界面的执行环境。 |
| [**dok3orchestrator**](https://github.com/wooring12/dok3orchestrator) | Go · MCP · A2A · ACP | 通过标准协议桥接 Claude Code、Codex、Antigravity、Hermes 等多 Agent CLI，支持协作研发与交叉评审的编排器 *(fork)*。 |

### 知识管道与开发环境

| 仓库 | 技术栈 | 解决的问题与架构 |
| :--- | :--- | :--- |
| [**rag-pipe**](https://github.com/wooring12/rag-pipe) | Go · PostgreSQL · pgvector | 提供文档解析、分块、向量化入库与向量检索 CLI/API 的轻量 RAG 管道。 |
| [**auto-ontology-local**](https://github.com/wooring12/auto-ontology-local) | Python · Docker | 将 NVIDIA `auto-ontology` 接入本地 SGLang/vLLM 与 PostgreSQL 的补丁及 Compose 配置。 |
| [**ubuntudevsetting**](https://github.com/wooring12/ubuntudevsetting) | Bash · Zsh · Python | 模块化、可复现的 Ubuntu 开发桌面、Zsh、状态栏监控与 macOS 键位自动配置工具。 |
| [**wooring12.github.io**](https://wooring12.github.io) | Jekyll · Markdown | 深度学习、LLM/RAG、计算机视觉、医学 AI、强化学习与机器学习技术博客。 |

### 研究背景精选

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

**资格认证：** NVIDIA Fundamentals of Deep Learning · NVIDIA Transformer-Based NLP · Microsoft Certified: Azure AI Fundamentals · Azure Data Fundamentals
