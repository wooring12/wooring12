<p align="left">
  <a href="README.md"><img src="https://img.shields.io/badge/English-view-555?style=flat-square" alt="English"></a>
  <a href="README.ko.md"><img src="https://img.shields.io/badge/%ED%95%9C%EA%B5%AD%EC%96%B4-view-555?style=flat-square" alt="한국어"></a>
  <a href="README.zh.md"><img src="https://img.shields.io/badge/%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-selected-1f5fa8?style=flat-square" alt="简体中文"></a>
  <img src="https://komarev.com/ghpvc/?username=wooring12&style=flat-square" alt="Profile Views" />
</p>

# Yurim Oh (`@wooring12`)

**AI Platform & LLM DevOps Engineer** — *设计可运维的本地部署 LLM 基础设施，以及让编码 Agent 稳定可控的结构与工具链。*

[Blog](https://wooring12.github.io) · [LinkedIn](https://www.linkedin.com/in/yurim-oh-225001285/)

---

## Summary

我从数据分析、机器学习、神经网络与图像自回归/生成模型（GAN、VAE、DDPM）起步，经由自然语言处理与 Transformer 深入研究生阶段的轻量化医学影像分割与知识增强 LLM 研究。目前在企业一线负责**本地/物理隔离 AI 基础设施与 AX Agent 开发**，同时系统夯实操作系统、网络、数据库、安全与 CI/CD 等传统 IT 根基。

当前最核心的方向是 **LLM DevOps**：将开源权重模型与 Agent 从一次性演示推进为可复现、可观测、可审计的生产平台。

### 工程理念

- **架构设计与问题拆解重于代码生成速度。** 在 AI 辅助编程已能快速生成后端、前端、数据库与网关的时代，单纯“写出来”不再构成壁垒；真正决定系统生命力的是问题定义、边界划分与数据流设计。
- **用工具约束 Agent，而非凭感觉使用。** 驾驭编码 Agent 靠的不是更长的提示词，而是围绕它构建基础设施——统一 Harness、密钥隔离、沙箱执行、调用图影响面分析与会话级可观测性，让每次修改都可验证。
- **可运维的平台重于演示。** 在受监管的物理隔离环境中，模型权重、容器镜像与依赖都必须支持审慎引入、漏洞修复、SBOM 追踪与小团队可复现的 GitOps 部署。

---

## 经历与教育

- **AI 平台工程师 · 金融行业** *(2026 – 至今)* — 在企业 AX 项目中端到端规划并构建封闭网络 LLM 推理服务、GraphRAG 知识管道、GitOps/CI·CD、LLM 网关与业务自动化 Agent 基础设施。
- **研究实习生 · Dareesoft** *(WEMEET 项目)* · **研究实习生 · 韩国农村振兴厅** *(WEMEET 项目)*
- **证书项目** · University of Toronto C-MORE Lab（多伦多大学 C-MORE 实验室）
- **农业 AI 硕士**，全州大学 *(预计 2027 年 2 月毕业)* · **人工智能学士**，全州大学 *(2025)*

---

## 项目

### LLM 服务与 GitOps

| 仓库 | 技术栈 | 解决的问题与架构 |
| :--- | :--- | :--- |
| [**llmservingops**](https://github.com/wooring12/llmservingops) | Python · KServe · vLLM · LiteLLM · Argo CD | 物理隔离环境下的 LLM 推理服务、安全校验（漏洞修复/SBOM）与 GitOps 部署流水线配置。 |

### Agent Harness · 编排与验证工具

为解决 Agent 投入真实研发运维后的安全、一致性、影响验证与可观测性缺口而构建的工具集：

| 仓库 | 技术栈 | 解决的问题与架构 |
| :--- | :--- | :--- |
| [**harnesser**](https://github.com/wooring12/harnesser) | Go | 单文件 CLI，提供跨 Agent 通用 Harness、无侵入仓库挂载、Argon2id+AES-256-GCM 密钥保险库与脱敏会话历史。 |
| [**agent-console**](https://github.com/wooring12/agent-console) | Go · PostgreSQL | 将 LiteLLM 请求日志按 Agent 会话与工具调用维度索引可视化，并统一管理虚拟密钥的观测门户。 |
| [**code-impact**](https://github.com/wooring12/code-impact) | Go · OpenSearch · SQLite | 结合混合检索与调用图分析代码变更影响面，用于验证 Agent 修改安全性的容器化工具。 |
| [**agent-scratch**](https://github.com/wooring12/agent-scratch) | Rust · Axum · React · pgvector | 集成文档入库、混合检索、Agent 循环、沙箱运行与监控界面的执行环境。 |
| [**dok3orchestrator**](https://github.com/wooring12/dok3orchestrator) | Go · MCP · A2A · ACP | 通过标准协议桥接 Claude Code、Codex、Antigravity、Hermes 等多 Agent CLI 的编排器 *(fork)*。 |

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

- **LLM Serving & Gateway:** `vLLM` · `SGLang` · `LiteLLM` · `KServe` · Quantization · OpenAI-compatible APIs
- **Agentic Engineering:** `MCP` · `A2A` · `ACP` · `LangGraph` · Claude Code · Codex CLI · Antigravity CLI · Tool Calling / Structured Output
- **DevOps & Infrastructure:** `Kubernetes` · `GPU Operator` · `Docker` · `Argo CD` · `Jenkins` · `GitLab` · `Harbor` · `Nginx` · `Linux` · `SBOM (CycloneDX)` · 物理隔离运维
- **Knowledge & Data:** `PostgreSQL` · `pgvector` · `Neo4j` · `OpenSearch` · `Redis` · `SQLite` · Hybrid Retrieval · GraphRAG
- **Languages & ML Core:** `Go` · `Python` · `Rust` · `TypeScript` · `Bash` · `SQL` · `PyTorch` · `Transformers` · `PEFT/LoRA` · `U-Net` · 生成模型（GAN/VAE/DDPM）

---

**资格认证：** NVIDIA Fundamentals of Deep Learning · NVIDIA Transformer-Based NLP · Microsoft Certified: Azure AI Fundamentals · Azure Data Fundamentals
