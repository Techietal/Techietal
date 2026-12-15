<h1 align="center">Silaparasetti Lohith</h1>

<h3 align="center">
Software Engineer — LLM Agents, Semantic Search/RAG & Python/FastAPI Systems
</h3>

<p align="center">
Building production tool-using agents, hybrid semantic retrieval pipelines, LLM evaluation rubrics, and reliable cloud backends.
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/lohith-silaparasetti/">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="mailto:lohith.its@gmail.com">
    <img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
  </a>
  <a href="https://www.nature.com/articles/s41598-026-49785-5">
    <img src="https://img.shields.io/badge/Publication-Scientific_Reports-181717?style=for-the-badge&logo=springernature&logoColor=white" alt="Publication" />
  </a>
</p>

---

## About Me

Software Engineer at **Biz2X** (previously **MAQ Software**), focused on shipping production AI systems and backend infrastructure:

- **LLM Agents & Memory:** Multi-agent orchestration (LangGraph, Microsoft Agent Framework), tool calling, durable PostgreSQL checkpointing, and human-in-the-loop (HITL) pause/resume.
- **Semantic Search & RAG:** Hybrid retrieval (Reciprocal Rank Fusion), `pgvector` and `ChromaDB` indexing, HyDE, code knowledge graphs, and incremental webhook-driven embedding pipelines.
- **Reliability & Evaluation:** Deterministic + LLM hybrid evaluation rubrics, structured JSON outputs with schema guardrails, and containerized cloud deployments (AWS, GCP Cloud Run, Docker).

---

## Featured Systems

### [Order-To-Cash Agent Platform](https://github.com/Techietal/Order-To-Cash-Agent)
*Python, FastAPI, Microsoft Agent Framework, PostgreSQL, ChromaDB, GLiNER, XGBoost, Celery, Redis, Docker, React*

- Built **5 tool-using domain agents** (KYC, Credit, Cash Application, Disputes, Collections) with depth-guarded agent-to-agent handoffs, proactive lifespan monitoring, and primary/fallback LLM routing.
- Engineered custom async **PostgreSQL JSONB checkpointing** (`psycopg3`) for durable agent memory and tool-level HITL escalation/resume.
- Integrated **ChromaDB** semantic matching (`all-MiniLM-L6-v2`), **GLiNER** entity extraction, **XGBoost** risk scoring, and RBAC-secured **FastAPI** control-plane APIs.

### [Project Pulse — Multi-Agent Engineering Health Platform](https://github.com/Techietal/Project-Pulse)
*Python, LangGraph, ChromaDB, Pydantic, Streamlit, Docker*

- Built a **LangGraph** multi-agent pipeline (Status, Scope, Risk, Report, Cross-Project) analyzing Azure DevOps work items, PRs, and builds concurrently via `ThreadPoolExecutor` with per-project error isolation.
- Implemented stateful sprint-baseline persistence in **ChromaDB** for scope-drift tracking and deterministic weighted risk scoring (0–100) backed by **Pydantic**-validated thresholds, `tenacity` retries, and graceful LLM fallbacks.
- Engineered a guarded **LLM structured-JSON action planner** for work-item and sprint CRUD with allowlisted fields, dry-run/delete gates, `pytest` unit tests, a Streamlit dashboard, and Docker Compose packaging.

---

## Other Notable Repositories

| Repository | Focus |
|---|---|
| [GeminiNote](https://github.com/Techietal/GeminiNote) | Document understanding, embeddings, and chat over uploaded files |
| [Task-scheduling-algorithms](https://github.com/Techietal/Task-scheduling-algorithms) | Energy-aware and heterogeneous cloud workflow scheduling heuristics |
| [Effective-Heart-Disease-prediction-using-hybrid-machine-learning-techniques](https://github.com/Techietal/Effective-Heart-Disease-prediction-using-hybrid-machine-learning-techniques) | Hybrid ensemble clinical ML evaluation (XGBoost, SVM, Random Forest) |

---

## Research & Honors

- **Publication:** [*Energy-constrained workflow scheduling for DVFS-enabled heterogeneous systems in cloud computing environments*](https://www.nature.com/articles/s41598-026-49785-5) — *Scientific Reports*, Springer Nature (2026)
- **Institute Gold Medalist:** B.Tech in Information Technology (CGPA: 9.62/10), Indian Institute of Information Technology, Sonepat
- **Competitive Programming:** Ranked **73rd** in ICPC 2025 Kanpur Regionals (396th in ICPC 2025 Preliminary; 431st in ICPC 2024 Preliminary)

---

## Core Tech Stack

- **Languages:** Python, C++, Java, JavaScript, SQL
- **Agents, RAG & LLMs:** LangGraph, LangChain, Microsoft Agent Framework, Hybrid Retrieval (RRF), `pgvector`, `ChromaDB`, Knowledge Graphs, HyDE, Structured Outputs, LLM Evaluation, MCP
- **Backend & Infrastructure:** FastAPI, Pydantic, PostgreSQL, Redis, Celery, Docker, AWS, GCP (Cloud Run), GitLab CI/CD, GitHub Actions, React

---

## Activity

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/github-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="assets/github-snake.svg" />
    <img alt="GitHub contribution snake animation" src="assets/github-snake.svg" />
  </picture>
</p>
