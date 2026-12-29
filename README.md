<div align="center">
  <h1>Hamza Shaikh</h1>
  <p><strong>GenAI Developer &amp; AI Engineer | LangChain · LangGraph · FastMCP (MCP) · Agentic AI &amp; RAG</strong></p>
  <p>📍 Mumbai, Maharashtra, India · Python · FastAPI · OpenRouter · Ollama · Certified in <strong>Advanced RAG &amp; FastAPI (CampusX)</strong> · Building <strong>Production RAG Capstone</strong></p>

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

I built my foundation in Python, SQL, data analytics, and data engineering first—completing a Computer Science Diploma (2021–2024) and a dedicated upskilling year (Jul 2024–Jun 2025)—before transitioning into GenAI development in mid-2026 while pursuing my lateral-entry B.Sc. IT at VSIT, Mumbai (`2025–2027`, `CGPA: 8.6`). Today, I focus on building **Agentic AI workflows**, **Model Context Protocol (MCP) servers**, and **production LLM tool-calling backends** using **LangChain**, **LangGraph**, **FastMCP**, and **FastAPI**, backed by strong relational and columnar data foundations in **DuckDB**, **PostgreSQL**, and **MySQL**.

* 🎯 **Open To:** GenAI Developer, AI Engineer, LLM / MCP Application Engineer, and Python Backend roles
* 🤖 **GenAI &amp; Agentic AI:** `LangChain`, `LangGraph` (State, Nodes, Edges, Checkpointing, ReAct, Plan-and-Execute, Reflection), `FastMCP (MCP)`, `LLM Tool Calling`, structured **XML + Markdown Prompt Engineering**, `OpenRouter API`, and local `Ollama`
* 🔎 **RAG &amp; Retrieval Architecture:** Document Loaders &amp; Chunking (`Recursive`, `Semantic`, `Markdown`, `Code`, metadata filtering), Embeddings &amp; Distance Metrics, Vector Stores (`IVF`, `HNSW`), **Hybrid Search (Dense + BM25)**, `MMR`, `Ensemble`, `Multi-Query`, `Self-Query`, `Parent Document`, `Contextual Compression`, Advanced RAG Patterns (`RAG Fusion/RRF`, `HyDE`, `CRAG`, `Self-RAG`, `Graph &amp; Multimodal RAG`), **RAGAS Evaluation** (`evaluate()` &amp; per-metric scoring), Reranking, `LangSmith` Monitoring &amp; Debugging, and Caching &amp; Cost Optimization
* 📜 **Certifications:** **Advanced RAG** (CampusX, Dec 2026) &amp; **FastAPI for Machine Learning** (CampusX, Dec 2026)
* 📚 **Building Next:** Production RAG Capstone
* ⚙️ **Engineering Principle:** Every production claim is backed by runnable repositories, static type checks (`mypy`, `flake8`, `Ruff`), and automated `pytest` suites

---

### 🛠️ Tech Stack

| Domain | Technologies |
| :--- | :--- |
| **GenAI &amp; Agentic AI** | LangChain, LangGraph (State, Checkpointing, ReAct, Plan-and-Execute, Reflection), FastMCP, Model Context Protocol (MCP), Agentic RAG, LLM Tool Calling, Prompt Engineering (XML + Markdown), OpenRouter API, Ollama, Structured Outputs |
| **RAG &amp; Retrieval Architecture** | Document Loaders, Recursive/Semantic/Markdown/Code Chunking, Metadata Filtering, Embeddings, Vector Stores (IVF, HNSW), Hybrid Search (Dense + BM25), MMR, Ensemble, Multi-Query, Self-Query, Parent Document &amp; Contextual Compression, RAG Fusion (RRF), HyDE, CRAG, Self-RAG, Graph &amp; Multimodal RAG, RAGAS Evaluation (`evaluate()` &amp; per-metric scoring), Reranking, LangSmith Monitoring &amp; Debugging, Caching &amp; Cost Optimization |
| **Advancing Now** | Production RAG Capstone |
| **Python Backend &amp; APIs** | Python, FastAPI, Django 5.2, Pydantic v2, Uvicorn, ASGI Middleware, REST APIs |
| **Data &amp; Analytics** | DuckDB, Apache Parquet, PostgreSQL 18, MySQL 8.0, PyArrow, Pandas, NumPy, Scikit-learn, Star Schema Modeling, ETL, Power BI (DAX, Power Query) |
| **Quality &amp; DevOps** | pytest, mypy, flake8, Ruff, Docker, Playwright, GitHub Actions CI/CD, Git, uv, Render |

---

### 🚀 Featured Projects

#### 1. 🏏 CricPulse — Analytics API, FastMCP Server &amp; Developer Control Plane
🔗 **Repos:** [CricPulse-Engine](https://github.com/ShaikhHamza104/CricPulse-Engine) · [CricPulse-Portal](https://github.com/ShaikhHamza104/CricPulse-Portal) | 🌐 **Live:** [Portal](https://cricpulse-portal.onrender.com) · [Swagger API Docs](https://cricpulse-engine.onrender.com/docs) · [MCP Endpoint](https://cricpulse-engine.onrender.com/mcp)

```text
AI Clients (Claude · Antigravity · Cursor)
   ↓ FastMCP 4.2.9 (Streamable HTTP /mcp · 10 Live Tools · ipl-mcp-client Stdio Proxy)
FastAPI + DuckDB + Parquet OLAP Engine (1,243 IPL Matches · 295,732 Deliveries · <30ms)
   ◀── Constant-Time HMAC (X-Internal-Secret) ──▶
Django 5.2 + PostgreSQL 18 Control Plane (SHA-256 cric_live_ Keys · SSRF Allowlist · Live Showcase)
```

* **Data Plane &amp; MCP Server (`CricPulse-Engine`):** Engineered a **FastAPI + DuckDB + Apache Parquet** OLAP backend over **1,243 IPL matches &amp; 295,732 deliveries (2008–2026)** with `<30ms` aggregations, and converted the API into a live **FastMCP 4.2.9** server (Streamable HTTP `/mcp` exposing **10 live LLM tools** and `ipl://teams/aliases`) plus a zero-clone remote client &amp; Stdio proxy (`ipl-mcp-client`). Built for natural-language IPL queries inside Claude and Antigravity. Verified with **132 passing `pytest` tests**, **0 Mypy errors** (50 files), **0 Flake8 issues**, and Ruff formatting.
* **Control Plane (`CricPulse-Portal`):** Architected and security-audited a **Django 5.2 + PostgreSQL 18** developer portal using structured **XML + Markdown Prompt Engineering**, SHA-256 `cric_live_` API keys, SSRF proxy allowlists (`/analytics/proxy/`), constant-time HMAC internal auth, and a live Rivalry Showcase — verified with **61 automated `pytest` tests** (**193 total tests** across both repos).

#### 2. 📊 [Brazilian E-Commerce Analytics (Olist)](https://github.com/ShaikhHamza104/brazilian-ecommerce-analytics)
🔗 **Code &amp; Docs:** [GitHub](https://github.com/ShaikhHamza104/brazilian-ecommerce-analytics) | 📊 **Full 4-Page `.pbix` Dashboard:** [Google Drive](https://drive.google.com/drive/folders/1iOYZ7cEFiwEuk6G9I05ev7sRdD0DBiFi?usp=sharing)

```text
9 Relational CSVs ➔ MySQL 8.0 (3NF) ➔ Python / PyArrow Star Schema (7 Parquet Tables) ➔ Power BI + Analytical SQL
```

* Audited domain edge cases rather than blindly dropping rows: separated `customer_unique_id` from `customer_id` (`2,888` repeat buyers recovered) and preserved `2,957` non-delivered operational orders.
* Built 3 MySQL views and 5 CTE/window-function analytics scripts (`LAG`, `ROW_NUMBER`, `SUM OVER`), finding on-time orders average **4.29/5.0** vs **1.70/5.0** when delayed 8+ days, `17.65%` of merchants generate `79.99%` of revenue, and M+1 retention stays below `0.71%`.
* Backed by an installable Python package, **12 unit tests + 13 DB smoke tests (`25` total)**, `flake8`, and GitHub Actions CI.

#### 3. ⚡ [Zippy — Quick-Commerce Grocery Platform](https://github.com/ShaikhHamza104/Zippy)
* **React 18 + Node.js 24 + Dual-Database (MySQL 8.4 via Prisma + MongoDB 8.0 via Mongoose)** platform featuring atomic inventory reservation, **233 automated tests + Playwright E2E coverage**, multi-stage Docker, and GitHub Actions CI/CD.

#### 4. 📱 [SmartPulse — Mobile Phone Data Intelligence](https://github.com/ShaikhHamza104/SmartPulse)
* Automated Selenium/BeautifulSoup scraping (`500+` smartphone listings), KNN-imputed preprocessing, and trained Scikit-learn price predictor served via Flask &amp; Docker.

---

### 💼 Experience

**Software Engineer Intern** | *Techstalwarts Software Development LLP* | *Jun 2023 – Jul 2023* · *Mumbai, India (Remote)*

* Built modular Python data ingestion components to streamline backend data workflows.
* Assisted in developing and optimizing FastAPI / REST endpoints to improve data retrieval efficiency and schema consistency.
* Added ETL validation checks and reusable transformation scripts to catch bad records before loading.

---

### 🎓 Education &amp; Upskilling

* **B.Sc. in Information Technology** — *Vidyalankar School of Information Technology (VSIT), Mumbai* (`2025 – 2027` · `CGPA: 8.6`)
  * Entered via 2-year lateral entry after Diploma; transitioned focus into GenAI development in mid-2026.
* **Advanced RAG — Certificate of Completion** — *CampusX* (`Dec 2026`)
* **FastAPI for Machine Learning — Certificate of Completion** — *CampusX* (`Dec 2026`)
* **Independent Python &amp; Data Science Upskilling** — *Self-directed* (`Jul 2024 – Jun 2025`)
  * Completed *100 Days of Code (The Complete Python Pro Bootcamp)*
  * *CampusX Data Science program:* NumPy, Pandas, Matplotlib, Plotly, Seaborn, Advanced MySQL, Tableau, Power BI, ETL
* **Diploma in Computer Science** — *Anjuman-I-Islam's Abdul Razzak Kalsekar Polytechnic (AIARKP), Panvel* (`Jul 2021 – Jul 2024` · `First Class`)

---

### 📬 Connect

* **Portfolio:** [shaikhhamza104.github.io](https://shaikhhamza104.github.io/)
* **Resume:** [shaikhhamza104.github.io/resume.html](https://shaikhhamza104.github.io/resume.html)
* **Email:** [kmohdhamza10@gmail.com](mailto:kmohdhamza10@gmail.com)
* **LinkedIn:** [linkedin.com/in/hamza-shaikh-genai](https://www.linkedin.com/in/hamza-shaikh-genai/)
* **GitHub:** [github.com/ShaikhHamza104](https://github.com/ShaikhHamza104)
