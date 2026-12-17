<div align="center">

  <img src="./stats.svg" width="100%" alt="Contributions in the last year"/>

  <p align="center">
    <a href="https://iqumnov.com" title="Website"><img src="./icons/website.svg" width="36" height="36" alt="Website"/></a>&nbsp;<a href="https://t.me/iqumnov" title="Telegram"><img src="./icons/telegram.svg" width="36" height="36" alt="Telegram"/></a>
  </p>

  <a href="mailto:matvei@iqumnov.com">matvei@iqumnov.com</a>

</div>

<br/>

<p align="center">
⌍ Overview ⌎
</p>

**Data, Backend, Applied AI & Full-Stack Engineering.** Building order-to-cash ETL warehouses (PostgreSQL / ClickHouse), Python/FastAPI backend services, governed SQL/RAG gateways with MCP tool calling, TypeScript/React web interfaces, and executive BI KPI reporting.

*   **Experience:** 2+ years commercial experience at **MADI grupp** (Oct 2024 – Nov 2026) — **Lead Software Engineer** (SQL/ClickHouse marts, Python/FastAPI automation, ERP/CRM API integrations, KPI & Plan-Fact analytics).
*   **Education:** B.S. in Information Security (2023–2027), Moscow Polytechnic University — algorithms, relational/analytical DBs, Linux, distributed systems, applied ML.
*   **Co-founder & Full-Stack Engineer** at **Our Dynasty Art** (Modern Art Gallery) — production Next.js / TypeScript web archive, cryptographic COA verification registry, and image processing pipeline.
*   **Product & Analytics Highlight:** Winner of Lomonosov MSU Case Championship (Medical Analytical Platform track — product KPIs, analytics architecture, and stakeholder pitch).

---

<p align="center">
⌍ Core Initiatives ⌎
</p>

*   **[Commercial DWH](https://github.com/Iqumnov/Commercial-DWH)** &nbsp;·&nbsp; [Visit ↗](https://commercial-dwh.iqumnov.com)
    *   **Order-to-Cash ETL Pipeline, Entity Resolution (MDM) & Plan-vs-Actual Reporting Warehouse.**
    *   Consolidates multi-source CSV/JSON/webhook feeds by TAX ID (`inn_tax_id`) into canonical customer records (deterministic MDM deduplication across feeds), maintains **SCD Type 2** effective-dated SKU unit costs, and synchronizes daily **CBR XML FX rates** (`dim_fx_rates`).
    *   Executes 6 automated SQL reconciliation checks (`< 0.01 RUB` drift), exports 5-tab formula-driven **Excel** workbooks (`openpyxl`: `Executive_KPI`, `Finance_Plan_Fact`, `Commercial_OTIF`, `SKU_Pareto_ABC`, `DQ_Audit`), quarantines malformed rows, and supports idempotent webhook **DLQ replay**.
    *   Runs locally via SQLite/CLI, scales to **PostgreSQL 16 + ClickHouse (`ReplacingMergeTree` + `uniqExactState` MV) + Metabase + Prometheus/Grafana** in Docker, and includes a RU/EN Cloudflare Workers/Pages console.
    *   *Stack:* Python, SQL, PostgreSQL, ClickHouse, FastAPI, httpx, openpyxl, Pandas, Metabase, Prometheus, Docker.

*   **[QueryGate](https://github.com/Iqumnov/QueryGate)** &nbsp;·&nbsp; [Visit ↗](https://querygate.iqumnov.com)
    *   **Governed SQL Sandbox, Hybrid RAG & MCP Gateway for Analytics Marts and Corporate SOPs.**
    *   Sits directly downstream of [Commercial DWH](https://github.com/Iqumnov/Commercial-DWH) (`querygate sync-dwh`): combines hybrid retrieval (**BM25 + TF-IDF / `pgvector` embeddings** fused with Reciprocal Rank Fusion) and read-only SQL execution guarded by static CTE/relation allowlists, `LIMIT <= 100` clamping, and `sqlite3.set_authorizer`.
    *   Enforces 3-tier **RBAC** (`viewer`, `analyst`, `ops_admin`), regex **PII redaction** (phones, emails, TAX IDs, PANs) prior to cache/logs/LLM, prompt-injection blocking (RU/EN), and Redis/KV per-role rate limiting.
    *   Exposes a 6-tool **MCP JSON-RPC 2.0** server, supports local **Ollama**, OpenAI-compatible APIs, or Cloudflare Workers AI (`@cf/meta/llama-3.1-8b-instruct`), and gates releases on an **automated golden evaluation suite** (`100%` pass rate).
    *   *Stack:* Python, FastAPI, Pydantic, httpx, Redis, PostgreSQL (`pgvector`), MCP (JSON-RPC 2.0), TypeScript, Docker, pytest.

*   **[Artwork Cropper & Lightroom Suite](https://github.com/Iqumnov/artwork-cropper)**
    *   **Client-Side Perspective Scanner & 8-Channel Color Grading Web App.**
    *   Implements OpenCV.js contour detection and pure Canvas `3x3` homography perspective warping with a 3x mobile zoom loupe, live RGB/Luma histograms, tone curves, HSL color mixer, 30-step undo/redo history, and local preset persistence.
    *   *Stack:* TypeScript, React 18, Vite, Tailwind CSS, HTML5 Canvas, WebGL, OpenCV.js.

---

<p align="center">
⌍ Technical Skills ⌎
</p>

```text
┌── Languages ───────────► Python • SQL (PostgreSQL, ClickHouse) • TypeScript • Bash • C/C++ • Rust • Go
├── Data & Backend ──────► FastAPI • REST API • ETL / ELT & MDM • SCD Type 2 • openpyxl • Metabase • MCP (JSON-RPC 2.0)
├── Applied AI & ML ─────► Hybrid RAG (BM25 + Vector RRF) • LLM Multi-Agent Evals • Scikit-learn • Pandas • NumPy • Neo4j
├── Infra & Cloud ───────► Linux (RHEL/Debian) • Docker / Compose • Git • GitHub Actions • pytest • Redis • Prometheus & Grafana
└── Spoken Languages ────► English — C2 (Proficient / Advanced, EF SET 83/100) • Russian (Native) • French (A1/A2)
```

---

<p align="center">
⌍ Validation & Milestones ⌎
</p>

*   **[EF SET English Certificate — 83/100 (C2 Proficient / Advanced)](./Certifications/EF_SET_Certificate.pdf)** | [Verify (`cert.efset.org/q37Fn3`)](https://cert.efset.org/q37Fn3)
*   **[Neo4j Certified Professional](./Certifications/Neo4j_Certified_Professional_Certificate%20_GraphAcademy.pdf)** | Neo4j GraphAcademy · ID: `02e29261-cabf-480c-9994-fd6c424819c0`
*   **[Lomonosov MSU Case-Championship Winner](./Certifications/MSU_Winner_Matvei_Igumnov_Team_1.pdf)** | Medical Analytical Platform Track (Healthy Technologies)

---

<div align="center">
  <h2>Русская версия / Russian Version</h2>
</div>

<p align="center">
⌍ Описание ⌎
</p>

**Инженерия данных, бэкенд-разработка, прикладной ИИ и продуктовый Fullstack.** Проектирую аналитические хранилища (SQL, PostgreSQL / ClickHouse, ETL/MDM), серверные сервисы на Python/FastAPI, защищённые RAG/MCP-шлюзы, веб-интерфейсы на TypeScript/React и автоматизацию бизнес-KPI.

*   **Коммерческий опыт (2+ года, окт. 2024 – нояб. 2026):** **MADI grupp** — **Ведущий инженер-программист** (витрины SQL/ClickHouse, сервисы на Python/FastAPI, интеграции ERP/CRM, сквозные коммерческие KPI и отчётность план-факт).
*   **Образование:** Московский политехнический университет, бакалавриат 10.03.01 «Информационная безопасность» (2023–2027) — алгоритмы, реляционные/аналитические БД, Linux, распределённые системы, прикладное ML.
*   **Сооснователь и Fullstack-разработчик** **Our Dynasty Art (Галерея современного искусства)** — продакшен веб-платформа на Next.js / TypeScript, криптографический реестр COA и конвейер обработки изображений.
*   **Продуктовая аналитика:** Победитель кейс-чемпионата МГУ им. М. В. Ломоносова (трек медицинской аналитической платформы — продуктовая архитектура, метрики и защита перед жюри).

---

<p align="center">
⌍ Ключевые проекты ⌎
</p>

*   **[Commercial DWH](https://github.com/Iqumnov/Commercial-DWH)** &nbsp;·&nbsp; [Демо ↗](https://commercial-dwh.iqumnov.com)
    *   **Сквозной order-to-cash ETL-конвейер, MDM по ИНН и план-факт отчётность.**
    *   Объединяет разрозненные CSV/JSON/вебхук-выгрузки контрагентов строго по ИНН (`inn_tax_id`, детерминированная MDM-дедупликация из разных источников), ведёт историю себестоимости SKU по схеме **SCD Type 2** и загружает курсы валют из XML ЦБ РФ (`dim_fx_rates`).
    *   Проводит 6 SQL-сверок целостности (`< 0.01 руб.` расхождения), выгружает 5-листовую книгу **Excel** с формулами (`openpyxl`: `Executive_KPI`, `Finance_Plan_Fact`, `Commercial_OTIF`, `SKU_Pareto_ABC`, `DQ_Audit`), отправляет битые строки в карантин и поддерживает идемпотентный **replay DLQ**.
    *   Работает автономно в SQLite, в стеке `Docker Compose` (**PostgreSQL 16 + ClickHouse `ReplacingMergeTree` / `uniqExactState` MV + Metabase + Prometheus/Grafana**) и с двуязычной веб-консолью (RU/EN).
    *   *Стек:* Python, SQL, PostgreSQL, ClickHouse, FastAPI, httpx, openpyxl, Pandas, Metabase, Prometheus, Docker.

*   **[QueryGate](https://github.com/Iqumnov/QueryGate)** &nbsp;·&nbsp; [Демо ↗](https://querygate.iqumnov.com)
    *   **Защищённый SQL-шлюз, гибридный RAG и MCP-сервер к аналитическим витринам и регламентам.**
    *   Напрямую интегрируется с [Commercial DWH](https://github.com/Iqumnov/Commercial-DWH) (`querygate sync-dwh`): сочетает гибридный поиск (**BM25 + векторное ранжирование `TF-IDF / pgvector` RRF**) и безопасный read-only SQL через статический allowlist таблиц, `LIMIT <= 100` и драйверный `sqlite3.set_authorizer`.
    *   Обеспечивает 3 роли **RBAC** (`viewer`, `analyst`, `ops_admin`), маскирование **PII** (телефоны, email, ИНН, карты) до кэша, логов и LLM, защиту от prompt injection (RU/EN) и rate-limit через Redis/KV.
    *   Включает **MCP-сервер (JSON-RPC 2.0)** на 6 инструментов, подключение к локальной **Ollama** / внешним LLM или Workers AI и **автоматические регрессионные golden-проверки** качества (`100%`).
    *   *Стек:* Python, FastAPI, Pydantic, httpx, Redis, PostgreSQL (`pgvector`), MCP (JSON-RPC 2.0), TypeScript, Docker, pytest.

*   **[Artwork Cropper & Lightroom Suite](https://github.com/Iqumnov/artwork-cropper)**
    *   **Клиентский сканер перспективы и 8-канальная цветокоррекция в браузере.**
    *   Выполняет коррекцию перспективы по 4 точкам через OpenCV.js и матрицу гомографии `3x3`, живые RGB/Luma-гистограммы, тоновые кривые, HSL-микшер, историю из 30 шагов Undo/Redo и экспорт изображений без серверной обработки.
    *   *Стек:* TypeScript, React 18, Vite, Tailwind CSS, HTML5 Canvas, WebGL, OpenCV.js.

---

<p align="center">
⌍ Технические навыки ⌎
</p>

```text
┌── Языки ────────────────► Python • SQL (PostgreSQL, ClickHouse) • TypeScript • Bash • C/C++ • Rust • Go
├── Данные и бэкенд ──────► FastAPI • REST API • ETL / ELT & MDM • SCD Type 2 • openpyxl • Metabase • MCP (JSON-RPC 2.0)
├── Прикладной ИИ и ML ───► Hybrid RAG (BM25 + Vector RRF) • LLM Multi-Agent Evals • Scikit-learn • Pandas • NumPy • Neo4j
├── Инфра и облака ───────► Linux (RHEL/Debian) • Docker / Compose • Git • GitHub Actions • pytest • Redis • Prometheus & Grafana
└── Языки общения ────────► Русский (родной) • Английский — C2 (Proficient / Advanced, EF SET 83/100) • Французский (A1/A2)
```

---

<p align="center">
⌍ Сертификаты и достижения ⌎
</p>

*   **[EF SET English Certificate — 83/100 (C2 Proficient / Advanced)](./Certifications/EF_SET_Certificate.pdf)** | [Проверка (`cert.efset.org/q37Fn3`)](https://cert.efset.org/q37Fn3)
*   **[Neo4j Certified Professional](./Certifications/Neo4j_Certified_Professional_Certificate%20_GraphAcademy.pdf)** | Neo4j GraphAcademy · ID: `02e29261-cabf-480c-9994-fd6c424819c0`
*   **[Победитель кейс-чемпионата МГУ им. М. В. Ломоносова](./Certifications/MSU_Winner_Matvei_Igumnov_Team_1.pdf)** | Трек медицинской аналитической платформы (Healthy Technologies)
