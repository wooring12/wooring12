<p align="left">
  <a href="README.md"><img src="https://img.shields.io/badge/English-view-555?style=flat-square" alt="English"></a>
  <a href="README.ko.md"><img src="https://img.shields.io/badge/%ED%95%9C%EA%B5%AD%EC%96%B4-selected-1f5fa8?style=flat-square" alt="한국어"></a>
  <a href="README.zh.md"><img src="https://img.shields.io/badge/%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-view-555?style=flat-square" alt="简体中文"></a>
  <img src="https://komarev.com/ghpvc/?username=wooring12&style=flat-square" alt="Profile Views" />
</p>

# Yurim Oh (`@wooring12`)

**AI Platform & LLM DevOps Engineer** — *운영 가능한 온프레미스 LLM 인프라와, 에이전트가 신뢰할 수 있게 일하는 구조·도구를 설계합니다.*

[Blog](https://wooring12.github.io) · [LinkedIn](https://www.linkedin.com/in/yurim-oh-225001285/)

---

## Summary

데이터 분석, 머신러닝, 신경망과 이미지 재귀·생성 모델(GAN, VAE, DDPM)에서 출발해 자연어처리와 Transformer를 거쳐, 석사 과정에서는 경량 의료영상 분할과 지식 통합 LLM을 연구했습니다. 현재는 IT 현장에서 **온프레미스·폐쇄망 AI 인프라와 AX용 에이전트**를 구축하면서, 운영체제·네트워크·데이터베이스·보안·CI/CD 같은 전통 IT의 기반을 함께 다지고 있습니다.

가장 깊이 파고드는 영역은 **LLM DevOps**입니다. 오픈웨이트 모델과 에이전트를 일회성 데모에 머물지 않고, 재현·관측·감사가 가능한 실제 운영 플랫폼으로 만드는 데 집중합니다.

### 엔지니어링 관점

- **코드 생성 속도보다 문제 정의와 구조 설계.** 바이브코딩으로 백엔드·프론트엔드·DB·게이트웨이를 빠르게 만들어내는 시대에는 구현량 자체가 변별력이 되지 않습니다. 문제를 정확히 쪼개고 경계·데이터 흐름·실패 지점을 설계하는 역량이 시스템의 품질을 결정합니다.
- **에이전트를 감이 아니라 도구로 통제.** 에이전트를 잘 다룬다는 것은 프롬프트를 길게 쓰는 일이 아닙니다. 공용 하네스, 시크릿 격리, 샌드박스 실행, 콜그래프 영향도 검증, 세션 단위 관측성처럼 에이전트의 실수를 구조적으로 막아 주는 도구를 직접 만들어 운용합니다.
- **데모보다 폐쇄망에서도 돌아가는 운영.** 규제와 망분리 환경에서는 모델 가중치, 컨테이너 이미지, 의존성 하나까지 반입·취약점 패치·SBOM 관리·GitOps 배포가 소규모 팀에서도 재현 가능해야 합니다.

---

## 이력

- **AI Platform Engineer · 금융권** *(2026 – 현재)* — AX 프로그램에서 폐쇄망 오픈웨이트 LLM 서빙, GraphRAG 지식 파이프라인, GitOps/CI·CD, LLM 게이트웨이 및 업무 자동화 에이전트 인프라를 기획·구축.
- **연구 인턴 · Dareesoft** *(WEMEET 프로그램)* · **연구 인턴 · 농촌진흥청** *(WEMEET 프로그램)*
- **수료 과정** · University of Toronto C-MORE Lab
- **전주대학교 Agro AI 석사** *(2027년 2월 졸업 예정)* · **전주대학교 인공지능학 학사** *(2025)*

---

## 프로젝트

### LLM 서빙 & GitOps

| 저장소 | 스택 | 해결한 문제와 구조 |
| :--- | :--- | :--- |
| [**llmservingops**](https://github.com/wooring12/llmservingops) | Python · KServe · vLLM · LiteLLM · Argo CD | 폐쇄망 LLM 추론 서빙, 보안 검증(취약점 패치·SBOM) 및 GitOps 배포 파이프라인 운영 구성. |

### 에이전트 하네스 · 오케스트레이션 · 검증 도구

에이전트를 실무 개발과 운영에 투입하며 마주친 보안·일관성·검증·관측성 공백을 메우기 위해 직접 만든 도구들입니다.

| 저장소 | 스택 | 해결한 문제와 구조 |
| :--- | :--- | :--- |
| [**harnesser**](https://github.com/wooring12/harnesser) | Go | 멀티 에이전트 공용 하네스, 비침습 저장소 연결, Argon2id+AES-256-GCM 시크릿 볼트, 민감정보 스크러빙 세션 이력을 제공하는 단일 바이너리 CLI. |
| [**agent-console**](https://github.com/wooring12/agent-console) | Go · PostgreSQL | LiteLLM 요청 로그를 에이전트 세션·도구 호출 단위로 색인·시각화하고 가상 키를 관리하는 LLM 관측 포털. |
| [**code-impact**](https://github.com/wooring12/code-impact) | Go · OpenSearch · SQLite | 하이브리드 검색과 콜그래프로 코드 변경 영향도를 분석해 에이전트 수정의 안전성을 검증하는 컨테이너 도구. |
| [**agent-scratch**](https://github.com/wooring12/agent-scratch) | Rust · Axum · React · pgvector | 문서 적재·하이브리드 검색, 에이전트 실행 루프, 샌드박스 런타임과 관제 UI를 통합한 실행 환경. |
| [**dok3orchestrator**](https://github.com/wooring12/dok3orchestrator) | Go · MCP · A2A · ACP | Claude Code·Codex·Antigravity·Hermes 등 멀티 에이전트 CLI를 표준 프로토콜로 연결하는 오케스트레이터 *(fork)*. |

### 지식 파이프라인 & 개발 환경

| 저장소 | 스택 | 해결한 문제와 구조 |
| :--- | :--- | :--- |
| [**rag-pipe**](https://github.com/wooring12/rag-pipe) | Go · PostgreSQL · pgvector | 문서 파싱·청킹·임베딩·적재와 벡터 검색을 CLI·HTTP API로 제공하는 경량 RAG 파이프라인. |
| [**auto-ontology-local**](https://github.com/wooring12/auto-ontology-local) | Python · Docker | NVIDIA `auto-ontology`를 로컬 SGLang·vLLM 및 PostgreSQL과 연동하기 위한 패치·Compose 오버라이드 모음. |
| [**ubuntudevsetting**](https://github.com/wooring12/ubuntudevsetting) | Bash · Zsh · Python | Ubuntu GNOME·Zsh·상단바 시스템 모니터·macOS 키배열·문서 뷰어를 재현 가능하게 구성하는 모듈형 자동 세팅 도구. |
| [**wooring12.github.io**](https://wooring12.github.io) | Jekyll · Markdown | 딥러닝·LLM/RAG·컴퓨터비전·의료 AI·강화학습·머신러닝 학습 기록 기술 블로그. |

### 주요 연구 이력

- **LAG-UNet** — 자원 제약 임상 환경을 위한 Adaptive Gating 기반 경량 뇌종양 MRI 분할 모델 연구.
- **KG-LLM Token Injection** — 지식 그래프 임베딩(`TransE`, `RotatE`, `DistMult`)을 LLM 토큰 공간에 투영해 multi-hop 추론을 수행하는 연구.
- **법률 GraphRAG & Multi-Hop QA** — 법령·판례 문서의 SPO triple 추출, Neo4j + OpenSearch 하이브리드 검색 및 평가 하네스 구축.
- **GRPO 사후 학습 실험** — 적응형 임계값과 그룹 구성 가중치를 적용해 vanilla GRPO 대비 추론 학습 효율을 검증한 실험.

---

## 기술 스택

- **LLM Serving & Gateway:** `vLLM` · `SGLang` · `LiteLLM` · `KServe` · Quantization · OpenAI-compatible APIs
- **Agentic Engineering:** `MCP` · `A2A` · `ACP` · `LangGraph` · Claude Code · Codex CLI · Antigravity CLI · Tool Calling / Structured Output
- **DevOps & Infrastructure:** `Kubernetes` · `GPU Operator` · `Docker` · `Argo CD` · `Jenkins` · `GitLab` · `Harbor` · `Nginx` · `Linux` · `SBOM (CycloneDX)` · 망분리 운영
- **Knowledge & Data:** `PostgreSQL` · `pgvector` · `Neo4j` · `OpenSearch` · `Redis` · `SQLite` · Hybrid Retrieval · GraphRAG
- **Languages & ML Core:** `Go` · `Python` · `Rust` · `TypeScript` · `Bash` · `SQL` · `PyTorch` · `Transformers` · `PEFT/LoRA` · `U-Net` · 생성 모델 (GAN/VAE/DDPM)

---

**자격 및 수료:** NVIDIA Fundamentals of Deep Learning · NVIDIA Transformer-Based NLP · Microsoft Certified: Azure AI Fundamentals · Azure Data Fundamentals
