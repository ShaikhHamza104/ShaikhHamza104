<div align="center">
  <h1>Hamza Shaikh</h1>
  <p><strong>Aspiring GenAI Developer & Data Engineer | Python · FastAPI · SQL · DuckDB · Power BI</strong></p>
  <p>📍 Mumbai, India</p>

  <p>
    <a href="https://shaikhhamza104.github.io">
      <img src="https://img.shields.io/badge/Portfolio-2DD4BF?style=for-the-badge&logo=githubpages&logoColor=082026" alt="Portfolio" />
    </a>
    <a href="https://www.linkedin.com/in/hamza-shaikh-data/">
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

Final-year B.Sc. IT student at VSIT, Mumbai (`SGPA: 8.6`) building end-to-end data pipelines, FastAPI analytics services, and BI systems — currently expanding into **GenAI engineering** with **LangChain, LangGraph, and RAG**.

* 🎯 **Target Roles:** GenAI Developer (Entry-Level / Intern), Data Engineer, Analytics Engineer, Data / BI Analyst
* 🤖 **Currently Learning:** LangChain, LangGraph, and Retrieval-Augmented Generation (RAG) on top of FastAPI backends
* ⚙️ **Engineering Approach:** Modular Python packaging, SQL data modeling, automated `pytest` suites, type checking (`mypy`), linting (`flake8`), and Docker CI/CD

---

### 🛠️ Tech Stack

| Domain | Technologies |
| :--- | :--- |
| **GenAI (Learning)** | LangChain, LangGraph, RAG (Retrieval-Augmented Generation), Prompt Engineering |
| **APIs & Backend** | FastAPI, Django 5.2, Pydantic v2, Uvicorn, ASGI Middleware, REST APIs |
| **Data & Analytics** | Python (Pandas, NumPy, PyArrow, Scikit-learn), SQL (MySQL, DuckDB, PostgreSQL), Star Schema Modeling, ETL, Power BI (DAX, Power Query) |
| **Quality & DevOps** | pytest, mypy, flake8, Docker, GitHub Actions CI/CD, Git, uv, Render |

---

### 🚀 Featured Projects

#### 1. 🏏 CricPulse — IPL Analytics Engine & Developer Portal
🔗 **Repos:** [CricPulse-Engine](https://github.com/ShaikhHamza104/CricPulse-Engine) · [CricPulse-Portal](https://github.com/ShaikhHamza104/CricPulse-Portal) | 🌐 **Live:** [Portal](https://cricpulse-portal.onrender.com) · [Swagger API Docs](https://cricpulse-engine.onrender.com/docs)

```text
Cricsheet JSON (1,243 Matches) ➔ DuckDB/Parquet ETL ➔ FastAPI Engine ◀── X-Internal-Secret ──▶ Django 5.2 + PostgreSQL 18 Portal
```

* **Data Plane (`CricPulse-Engine`):** Built from scratch using **FastAPI + DuckDB + Parquet** over **1,243 IPL matches (295,732 deliveries)** with `<30ms` aggregations, OWASP headers, sliding-window rate limiting, **110 passing `pytest` tests**, **0 Flake8**, and **0 Mypy errors**.
* **Control Plane (`CricPulse-Portal`):** **Django 5.2 + PostgreSQL 18** developer portal with cryptographic SHA-256 API keys (`cric_live_...`), SSRF-hardened API workbench, and **61 passing `pytest` tests** (**171 total tests** across both services).

#### 2. 📊 [Brazilian E-Commerce Analytics (Olist)](https://github.com/ShaikhHamza104/brazilian-ecommerce-analytics)
🔗 **Code & Docs:** [GitHub](https://github.com/ShaikhHamza104/brazilian-ecommerce-analytics) | 📊 **Full 4-Page `.pbix` Dashboard:** [Google Drive](https://drive.google.com/drive/folders/1iOYZ7cEFiwEuk6G9I05ev7sRdD0DBiFi?usp=sharing)

```text
9 Relational CSVs ➔ MySQL 8.0 (3NF) ➔ Python / PyArrow Star Schema (7 Parquet Tables) ➔ Power BI + Analytical SQL
```

* Audited domain edge cases rather than blindly dropping rows: separated `customer_unique_id` from `customer_id` (`2,888` repeat buyers recovered) and preserved `2,957` non-delivered operational orders.
* Built 3 MySQL views and 5 CTE/window-function analytics scripts (`LAG`, `ROW_NUMBER`, `SUM OVER`), finding on-time orders average **4.29/5.0** vs **1.70/5.0** when delayed 8+ days, `~17.7%` of merchants generate `~80%` of revenue, and M+1 retention stays below `0.71%`.
* Backed by an installable Python package, **12 unit tests + 13 DB smoke tests (`25` total)**, `flake8`, and GitHub Actions CI.

#### 3. 🌾 [Agribusiness ML Pipeline](https://github.com/ShaikhHamza104/agribusiness-ml-internship)
* Four-week end-to-end ML pipeline analyzing global crop-yield drivers across FAO & World Bank data with modular preprocessing, visualization, automated `.docx` reporting, `pytest`, `mypy`, and `flake8`.

#### 4. ⚡ [Zippy — Quick-Commerce Grocery Platform](https://github.com/ShaikhHamza104/Zippy)
* **React 18 + Node.js 24 + Dual-Database (MySQL 8.4 via Prisma + MongoDB 8.0 via Mongoose)** platform featuring atomic stock reservation, **233 automated tests + 8 Playwright E2E tests**, multi-stage Docker, and GitHub Actions CI/CD.

#### 5. 📱 [SmartPulse — Mobile Phone Data Intelligence](https://github.com/ShaikhHamza104/SmartPulse)
* Selenium/BeautifulSoup scraping (`500+` smartphone listings), KNN-imputed preprocessing, trained ML price predictor served via Flask & Docker (`104hamza/smartpulse:v1`).

---

### 💼 Experience

**Software Engineer Intern** | *Techstalwarts Software Development LLP* | *Jun 2023 – Jul 2023*

* Built modular Python data ingestion components to streamline backend data workflows.
* Assisted in developing and optimizing FastAPI / REST endpoints to improve data retrieval efficiency and schema consistency.
* Added ETL validation checks and reusable transformation scripts to catch bad records before loading.

---

### 🎓 Education

* **B.Sc. in Information Technology** — *Vidyalankar School of Information Technology (VSIT), Mumbai* (`Jun 2026 – Apr 2027` · `SGPA: 8.6`)
* **Diploma in Computer Science** — *Anjuman-I-Islam's Abdul Razzak Kalsekar Polytechnic (AIARKP), Panvel* (`Jul 2021 – Jul 2024` · `First Class`)

---

### 📬 Connect

* **Portfolio:** [shaikhhamza104.github.io](https://shaikhhamza104.github.io)
* **Email:** [kmohdhamza10@gmail.com](mailto:kmohdhamza10@gmail.com)
* **LinkedIn:** [linkedin.com/in/hamza-shaikh-data](https://www.linkedin.com/in/hamza-shaikh-data/)
* **GitHub:** [github.com/ShaikhHamza104](https://github.com/ShaikhHamza104)
