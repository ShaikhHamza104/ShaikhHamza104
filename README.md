<div align="center">
  <h1>Hamza Shaikh</h1>
  <p><strong>GenAI &amp; Python Backend Engineer | LangGraph · Agentic RAG · pgvector · FastMCP (MCP)</strong></p>
  <p>📍 Mumbai, Maharashtra, India · FastAPI · PostgreSQL · DeepEval · LangSmith · OpenRouter · Ollama · Certified in <strong>Advanced RAG &amp; FastAPI (CampusX)</strong></p>

  <p>
    <a href="https://shaikhhamza104.github.io/">
      <img src="https://img.shields.io/badge/Portfolio-2DD4BF?style=for-the-badge&logo=githubpages&logoColor=082026" alt="Portfolio" />
    </a>
    <a href="https://www.linkedin.com/in/hamza-shaikh-genai/">
      <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
    </a>
    <a href="https://github.com/ShaikhHamza104">
      <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" />
    </a>
    <a href="mailto:kmohdhamza10@gmail.com">
      <img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
    </a>
  </p>
</div>

---

### 👋 About Me

I built my foundation in Python, SQL, data analytics, and data engineering first—completing a Computer Science Diploma (2021–2024) and a dedicated upskilling year (Jul 2024–Jun 2025)—before transitioning into GenAI development in mid-2026 while pursuing my lateral-entry B.Sc. IT at VSIT, Mumbai (`2025–2027`, `CGPA: 8.6`). Today, I build **production-oriented Agentic RAG systems**, **Model Context Protocol (MCP) servers**, and **permission-aware Python/FastAPI backends** backed by **LangGraph**, **PostgreSQL + pgvector**, **DuckDB**, **DeepEval**, and **LangSmith**.

* 🎯 **Open To:** GenAI Developer, AI Engineer, LLM / MCP Application Engineer, and Python Backend roles
* 🤖 **GenAI &amp; Agentic AI:** `LangChain`, `LangGraph` (`StateGraph`, `AsyncPostgresSaver`, `interrupt()` HITL, ReAct, Plan-and-Execute, Reflection), `FastMCP (MCP)`, `LLM Tool Calling`, structured **XML + Markdown Prompt Engineering**, `OpenRouter API`, and local `Ollama`
* 🔎 **RAG, Evaluation &amp; Observability:** Document Loaders &amp; Subsection-Aware Chunking (`Recursive`, `Semantic`, `Markdown`, `Code`), Embeddings, **PostgreSQL `pgvector`** (`HNSW` + exact scan), **Hybrid Search (Dense + Full-Text `tsvector` + RRF)**, **Document-Level RBAC** (`audiences` GIN), `Self-RAG`, `3-Tier Corrective RAG (C-RAG)` (+ gated Tavily fallback), Reranking, **DeepEval** (9 offline metrics &amp; 7 runtime input/output guardrails), and **LangSmith** (`LANGSMITH_HIDE_INPUTS/OUTPUTS` PII redaction)
* 📜 **Certifications:** **Advanced RAG** (CampusX, Dec 2026) &amp; **FastAPI for Machine Learning** (CampusX, Dec 2026)
* ⚙️ **Engineering Principle:** Every production claim is backed by runnable repositories, static type checks (`mypy --strict`, `Ruff`, `flake8`), database migrations (`Alembic`), and automated `pytest` + CI regression gates

---

### 🛠️ Tech Stack

| Domain | Technologies |
| :--- | :--- |
| **GenAI &amp; Agentic AI** | LangChain, LangGraph (`StateGraph`, `AsyncPostgresSaver`, HITL `interrupt()`), FastMCP, Model Context Protocol (MCP), Agentic RAG, LLM Tool Calling, Prompt Engineering (XML + Markdown), OpenRouter API, Ollama, Structured Outputs |
| **RAG, Evals &amp; Security** | Hybrid Search (`pgvector` Cosine + PostgreSQL FTS `tsvector` + RRF), Document-Level RBAC (`audiences` GIN), Self-RAG, 3-Tier C-RAG (+ Tavily), DeepEval (9 Metrics + 7 Input/Output Guardrails), RAGAS, LangSmith (Redacted Tracing), JWT `jti` Revocation, DB Rate Limits &amp; Quotas |
| **Python Backend &amp; APIs** | Python 3.12, FastAPI (Native Async SSE), Django 5.2, Pydantic v2, Uvicorn, ASGI Middleware, REST APIs |
| **Data &amp; Databases** | PostgreSQL (`pgvector`), Alembic, DuckDB, Apache Parquet, MySQL 8.0, PyArrow, Pandas, NumPy, Scikit-learn, Star Schema Modeling, Power BI |
| **Quality &amp; DevOps** | pytest (unit + live Postgres/pgvector integration), `mypy --strict`, Ruff, flake8, Docker, Playwright, GitHub Actions CI/CD, Git, uv |

---

### 🚀 Featured Projects

#### 1. 🤖 [KartNova Assist — Permission-Aware Agentic RAG Assistant](https://github.com/ShaikhHamza104/kartnova-assist)
🔗 **Repo:** [ShaikhHamza104/kartnova-assist](https://github.com/ShaikhHamza104/kartnova-assist) | 📖 **Case Study:** [Portfolio Breakdown](https://shaikhhamza104.github.io/#case-study-kartnova)

```text
Streamlit UI (SSE) ➔ FastAPI Async API (JWT jti + DB Rate Limit & Daily AI Quota)
   ↓ DeepEval Input Guardrails (Prompt Injection / Topical / Cybersecurity)
LangGraph StateGraph (AsyncPostgresSaver HITL · AgentThreadOwners RBAC)
   ├─ policy ➔ Hybrid pgvector + Audience RBAC ➔ Self-RAG ➔ 3-Tier C-RAG (+ Tavily)
   ├─ data / data_policy ➔ Validated DataQuery (Read-Only Scope & Salary SQL Guards)
   ├─ external ➔ Allowlisted Weather MCP / Tavily Web Search
   └─ action ➔ interrupt() Proposal ➔ Owner Resume ➔ Atomic SQL + audit_log
```

* **Document &amp; SQL RBAC + Security Hardening:** Enforces `HS256` JWTs with `jti` revocation (`POST /api/auth/logout`), PostgreSQL-backed shared rate limits (`request_rate_limits`), daily per-user AI quotas (`user_ai_usage`), strict `DataQuery` salary filter/sort blocking, `pgvector` `audiences && %s::text[]` GIN filtering, self-service thread deletion (`DELETE /api/chat/threads/{thread_id}`), and `APP_ENV=prod` lockdown of `/docs` &amp; `/api/diagnostics` via Alembic `0005_security_controls`.
* **3-Tier Hybrid + Corrective RAG &amp; Citations:** Achieves **30/30** expected-document hits (`hit@1 = 30/30`, `MRR = 1.000`) on policy benchmarks using `0.70 * dense + 0.30 * keyword` Self-RAG scoring, exact scan fallback, gated Tavily C-RAG, `_CitationStreamFilter`, and expandable document-grouped excerpts.
* **Verified Engineering Quality:** **114 automated `pytest` tests** (`112` offline unit/API/security/UI + `2` live `pgvector`/`AsyncPostgresSaver` tests on `kartnova_test`), **0 `mypy --strict` errors** across 69 files, `ruff` clean, LangSmith PII-redacted single-root tracing, and CI regression gates (**0/4** prompt-injection leaks).

#### 2. 🏏 CricPulse — Analytics API, FastMCP Server &amp; Developer Control Plane
🔗 **Repos:** [CricPulse-Engine](https://github.com/ShaikhHamza104/CricPulse-Engine) · [CricPulse-Portal](https://github.com/ShaikhHamza104/CricPulse-Portal) | 🌐 **Live:** [Portal](https://cricpulse-portal.onrender.com) · [Swagger API Docs](https://cricpulse-engine.onrender.com/docs) · [MCP Endpoint](https://cricpulse-engine.onrender.com/mcp)

```text
AI Clients (Claude · Antigravity · Cursor)
   ↓ FastMCP 4.2.9 (Streamable HTTP /mcp · 10 Live Tools · ipl-mcp-client Stdio Proxy)
FastAPI + DuckDB + Parquet OLAP Engine (1,243 IPL Matches · 295,732 Deliveries · <30ms)
   ◀── Constant-Time HMAC (X-Internal-Secret) ──▶
Django 5.2 + PostgreSQL 18 Control Plane (SHA-256 cric_live_ Keys · SSRF Allowlist · Live Showcase)
```

* **Data Plane &amp; MCP Server (`CricPulse-Engine`):** Engineered a **FastAPI + DuckDB + Apache Parquet** OLAP backend over **1,243 IPL matches &amp; 295,732 deliveries (2008–2026)** with `<30ms` aggregations, and converted the API into a live **FastMCP 4.2.9** server (Streamable HTTP `/mcp` exposing **10 live LLM tools** and `ipl://teams/aliases`) plus a zero-clone remote client &amp; Stdio proxy (`ipl-mcp-client`). Verified with **132 passing `pytest` tests**, **0 Mypy errors** (50 files), **0 Flake8 issues**, and Ruff formatting.
* **Control Plane (`CricPulse-Portal`):** Architected and security-audited a **Django 5.2 + PostgreSQL 18** developer portal using structured **XML + Markdown Prompt Engineering**, SHA-256 `cric_live_` API keys, SSRF proxy allowlists (`/analytics/proxy/`), constant-time HMAC internal auth, and a live Rivalry Showcase — verified with **61 automated `pytest` tests** (**193 total tests** across both repos).

#### 3. 📊 [Brazilian E-Commerce Analytics (Olist)](https://github.com/ShaikhHamza104/brazilian-ecommerce-analytics)
🔗 **Code &amp; Docs:** [GitHub](https://github.com/ShaikhHamza104/brazilian-ecommerce-analytics) | 📊 **Full 4-Page `.pbix` Dashboard:** [Google Drive](https://drive.google.com/drive/folders/1iOYZ7cEFiwEuk6G9I05ev7sRdD0DBiFi?usp=sharing)

```text
9 Relational CSVs ➔ MySQL 8.0 (3NF) ➔ Python / PyArrow Star Schema (7 Parquet Tables) ➔ Power BI + Analytical SQL
```

* Audited domain edge cases rather than blindly dropping rows: separated `customer_unique_id` from `customer_id` (`2,888` repeat buyers recovered) and preserved `2,957` non-delivered operational orders.
* Built 3 MySQL views and 5 CTE/window-function analytics scripts (`LAG`, `ROW_NUMBER`, `SUM OVER`), finding on-time orders average **4.29/5.0** vs **1.70/5.0** when delayed 8+ days, `17.65%` of merchants generate `79.99%` of revenue, and M+1 retention stays below `0.71%`.
* Backed by an installable Python package, **12 unit tests + 13 DB smoke tests (`25` total)**, `flake8`, and GitHub Actions CI.

#### 4. ⚡ [Zippy — Quick-Commerce Grocery Platform](https://github.com/ShaikhHamza104/Zippy)
* **React 18 + Node.js 24 + Dual-Database (MySQL 8.4 via Prisma + MongoDB 8.0 via Mongoose)** platform featuring atomic inventory reservation, **233 automated tests + Playwright E2E coverage**, multi-stage Docker, and GitHub Actions CI/CD.

#### 5. 📱 [SmartPulse — Mobile Phone Data Intelligence](https://github.com/ShaikhHamza104/SmartPulse)
* Automated Selenium/BeautifulSoup scraping (`500+` smartphone listings), KNN-imputed preprocessing, and trained Scikit-learn price predictor served via Flask &amp; Docker.

---

### 💼 Experience

**Software Engineer Intern** | *Techstalwarts Software Development LLP* | *Jun 2023 – Jul 2023* · *Mumbai, India (Remote)*

* Built modular Python data ingestion components to streamline backend data workflows.
* Assisted in developing and optimizing FastAPI / REST endpoints to improve data retrieval efficiency and schema consistency.
* Added ETL validation checks and reusable transformation scripts to catch bad records before loading.

---

### 🎓 Education &amp; Certifications

* **B.Sc. in Information Technology** — *Vidyalankar School of Information Technology (VSIT), Mumbai* (`2025 – 2027` · `CGPA: 8.6`)
  * Entered via 2-year lateral entry after Diploma; transitioned focus into GenAI engineering in mid-2026.
* **Advanced RAG — Certificate of Completion** — *CampusX* (`Dec 2026`)
* **FastAPI for Machine Learning — Certificate of Completion** — *CampusX* (`Dec 2026`)
* **Independent Python &amp; Data Science Upskilling** — *Self-directed* (`Jul 2024 – Jun 2025`)
  * Completed *100 Days of Code (The Complete Python Pro Bootcamp)* &amp; *CampusX Data Science program* (NumPy, Pandas, MySQL, Tableau, Power BI, ETL)
* **Diploma in Computer Science** — *Anjuman-I-Islam's Abdul Razzak Kalsekar Polytechnic (AIARKP), Panvel* (`Jul 2021 – Jul 2024` · `First Class`)

---

### 📬 Connect

* **Portfolio:** [shaikhhamza104.github.io](https://shaikhhamza104.github.io/)
* **Resume:** [shaikhhamza104.github.io/resume.html](https://shaikhhamza104.github.io/resume.html)
* **Email:** [kmohdhamza10@gmail.com](mailto:kmohdhamza10@gmail.com)
* **LinkedIn:** [linkedin.com/in/hamza-shaikh-genai](https://www.linkedin.com/in/hamza-shaikh-genai/)
* **GitHub:** [github.com/ShaikhHamza104](https://github.com/ShaikhHamza104)
