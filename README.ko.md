<p align="left">
  <a href="README.md"><img src="https://img.shields.io/badge/English-view-555?style=flat-square" alt="English"></a>
  <a href="README.ko.md"><img src="https://img.shields.io/badge/%ED%95%9C%EA%B5%AD%EC%96%B4-selected-1f5fa8?style=flat-square" alt="한국어"></a>
  <a href="README.zh.md"><img src="https://img.shields.io/badge/%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-view-555?style=flat-square" alt="简体中文"></a>
  <img src="https://komarev.com/ghpvc/?username=wooring12&style=flat-square" alt="Profile Views" />
</p>

# Yurim Oh (`@wooring12`)

**AI Platform & LLM DevOps Engineer** — *운영 가능한 온프레미스 LLM 인프라와, AI CI/CD·보안 검사·코드 리뷰·QA·이슈 관리까지 닫히는 에이전트 개발 구조를 설계합니다.*

[Blog](https://wooring12.github.io) · [LinkedIn](https://www.linkedin.com/in/yurim-oh-225001285/)

<p align="center">
  <img src="docs/history-terminal.gif" alt="엔지니어링 여정 터미널 — ML 기초에서 LLM DevOps까지" width="100%" />
</p>

---

## Summary

데이터 분석, 머신러닝, 신경망과 이미지 재귀·생성 모델(GAN, VAE, DDPM)에서 출발해 자연어처리와 Transformer를 거쳐, 석사 과정에서는 경량 의료영상 분할과 지식 통합 LLM을 연구했습니다. 현재는 IT 현장에서 **온프레미스·폐쇄망 AI 인프라와 AX용 에이전트**를 구축하면서, 운영체제·네트워크·데이터베이스·보안·CI/CD 같은 전통 IT의 기반을 함께 다지고 있습니다.

가장 깊이 파고드는 영역은 **LLM DevOps와 Agentic SDLC**입니다. 오픈웨이트 모델 서빙을 넘어 AI CI/CD, 코드 보안 검사, 멀티 에이전트 코드 리뷰, 자동 QA 검증, 이슈 기반 운영 거버넌스까지 하나로 이어지는 개발·운영 체계를 만듭니다.

### 엔지니어링 관점

- **코드 생성 속도보다 문제 정의와 구조 설계.** 바이브코딩으로 백엔드·프론트엔드·DB·게이트웨이를 빠르게 만들어내는 시대에는 구현량 자체가 변별력이 되지 않습니다. 문제를 정확히 쪼개고 경계·데이터 흐름·실패 지점을 설계하는 역량이 시스템의 품질을 결정합니다.
- **에이전트를 감이 아니라 도구로 통제.** 에이전트를 잘 다룬다는 것은 프롬프트를 길게 쓰는 일이 아닙니다. 공용 하네스, 시크릿 격리, 콜그래프 영향도 분석, 에이전트 간 교차 코드 리뷰, 샌드박스 QA처럼 실수를 구조적으로 걸러내는 도구를 직접 만들어 운용합니다.
- **AI CI/CD·보안·이슈 관리까지 하나의 루프로 닫기.** AI가 만든 코드는 시크릿·유출 차단 게이트, SBOM·취약점 패치, 재현 가능한 QA 검증, 그리고 실제 검증 근거 없이는 닫지 않는 이슈 트래킹과 결합될 때 비로소 현업에서 굴러갑니다.
- **데모보다 폐쇄망에서도 돌아가는 운영.** 규제와 망분리 환경에서는 모델 가중치, 컨테이너 이미지, 배포 파이프라인 하나까지 소규모 팀이 재현하고 감사할 수 있어야 합니다.

### LLM DevOps & Agentic SDLC 실무 영역

- **모델 서빙 & 공급망 보안** — 폐쇄망 오픈웨이트 모델 반입(`vLLM`, `SGLang`, `KServe`), 서빙 이미지 취약점 패치, `SBOM`/`AI-BOM`(CycloneDX), Kubernetes GPU Operator 운영.
- **AI CI/CD & GitOps** — `Jenkins(JCasC)`·`Argo CD`·`GitLab`·`Harbor` 기반 배포 자동화, 업무 SR·이슈 접수부터 코드 생성·검증·배포까지 연결하는 에이전트 CI/CD 파이프라인.
- **코드 보안 검사 & 유출 차단** — pre-commit·CI 단계 시크릿/개인정보/내부 경로 자동 탐지(`gitleaks`, Fail-Closed 산출물 검사), 암호화 시크릿 볼트, 최소 권한 접근 통제.
- **에이전트 코드 리뷰 & QA 자동화** — 멀티 에이전트 교차 코드 리뷰, 콜그래프 변경 영향도 검증(`code-impact`), 스모크 → 통합 → 샌드박스 단계별 QA 및 LLM Judge 기반 품질 평가.
- **이슈 관리 & 관측성** — 자체 호스팅 Git(`GitLab`/`Gitea`)에서 이슈·커밋·검증 증거를 연결하는 Issue-Driven 운영, LLM 게이트웨이 라우팅 및 세션·도구 호출 단위 감사 로그(`agent-console`).

---

## 아키텍처 맵

<p align="center">
  <img src="docs/architecture.svg" alt="LLM DevOps 및 Agentic SDLC 아키텍처 맵" width="100%" />
</p>

---

## 이력

- **AI Platform Engineer · 금융권** *(2026 – 현재)* — AX 프로그램에서 폐쇄망 오픈웨이트 LLM 서빙, GraphRAG 지식 파이프라인, LLM 게이트웨이, GitOps/AI CI·CD, 코드 보안 게이트, 자동 코드 리뷰·QA·이슈 연계 및 SR 자동 개발 에이전트 인프라를 기획·구축.
- **연구 인턴 · Dareesoft** *(WEMEET 프로그램)* · **연구 인턴 · 농촌진흥청** *(WEMEET 프로그램)*
- **수료 과정** · University of Toronto C-MORE Lab
- **전주대학교 Agro AI 석사** *(2027년 2월 졸업 예정)* · **전주대학교 인공지능학 학사** *(2025)*

---

## 프로젝트

### LLM 서빙 & GitOps

| 저장소 | 스택 | 해결한 문제와 구조 |
| :--- | :--- | :--- |
| [**llmservingops**](https://github.com/wooring12/llmservingops) | Python · KServe · vLLM · LiteLLM · Argo CD | 폐쇄망 LLM 추론 서빙, 컨테이너 보안 검증(취약점 패치·SBOM) 및 GitOps CI/CD 배포 파이프라인 운영 구성. |

### 에이전트 하네스 · 코드 리뷰 · QA · 관측 도구

에이전트를 실무 개발과 운영에 투입하며 마주친 보안·리뷰·QA·관측성 공백을 메우기 위해 직접 만든 도구들입니다.

| 저장소 | 스택 | 해결한 문제와 구조 |
| :--- | :--- | :--- |
| [**harnesser**](https://github.com/wooring12/harnesser) | Go | 멀티 에이전트 공용 하네스, 비침습 저장소 연결, Argon2id+AES-256-GCM 시크릿 볼트, 민감정보 스크러빙 세션 이력을 제공하는 단일 바이너리 CLI. |
| [**code-impact**](https://github.com/wooring12/code-impact) | Go · OpenSearch · SQLite | 하이브리드 검색과 콜그래프로 코드 변경 영향도를 분석해 에이전트 수정 전후의 코드 리뷰·QA 안전성을 검증하는 컨테이너 도구. |
| [**agent-console**](https://github.com/wooring12/agent-console) | Go · PostgreSQL | LiteLLM 요청 로그를 에이전트 세션·도구 호출 단위로 색인·시각화하고 가상 키·감사 이력을 관리하는 LLM 관측 포털. |
| [**agent-scratch**](https://github.com/wooring12/agent-scratch) | Rust · Axum · React · pgvector | 문서 적재·하이브리드 검색, 에이전트 실행 루프, 샌드박스 QA 런타임과 관제 UI를 통합한 실행 환경. |
| [**dok3orchestrator**](https://github.com/wooring12/dok3orchestrator) | Go · MCP · A2A · ACP | Claude Code·Codex·Antigravity·Hermes 등 멀티 에이전트 CLI를 표준 프로토콜로 연결해 협업·교차 리뷰를 지원하는 오케스트레이터 *(fork)*. |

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

**자격 및 수료:** NVIDIA Fundamentals of Deep Learning · NVIDIA Transformer-Based NLP · Microsoft Certified: Azure AI Fundamentals · Azure Data Fundamentals
