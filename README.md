<h1 align="center">Hi, I'm Sukrut Deshmukh 👋</h1>
<h3 align="center">Data & Analytics Engineer @ Ecozen</h3>

I design and run the data and API layer behind Ecozen's Ecofrost product line — from scheduled analytics pipelines pulling live telemetry, to the FastAPI services and React dashboards that operations teams use every day, to the ML models that diagnose equipment faults.

<br/>

## 🔭 What I'm working on

- **Zero First Year Failure Project** — reliability analytics to catch equipment issues before first-year failure.
- **Ecofrost Ops Hub** — full-stack operations platform: orders, RBAC, personal API tokens, department workflows (Sales, Service, Installation, Thermal, PHM), live data migrations from legacy sheets/forms.
- **Ecofrost V4 Dashboard** — role-gated monitoring & controls app over live system telemetry.
- **Solar AC Diagnostics API** — ML-based AC leakage diagnostics served over REST, WebSocket and MQTT.
- **Cold Storage & GTI analytics pipelines** — scheduled Prefect jobs: system info sync, performance stats, diagnostics, alerting, reporting, across 1,600+ deployed systems.
- **Production deployment & ops** — Windows EC2 server running Nginx + Let's Encrypt + NSSM services for everything above.

<br/>

## 🧰 Tech Stack

**Languages**
<p align="left">
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/python/python-original.svg" alt="python" width="36" height="36"/>
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/typescript/typescript-original.svg" alt="typescript" width="36" height="36"/>
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/javascript/javascript-original.svg" alt="javascript" width="36" height="36"/>
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/bash/bash-original.svg" alt="bash" width="36" height="36"/>
</p>

**Backend & APIs**
<p align="left">
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/fastapi/fastapi-original.svg" alt="fastapi" width="36" height="36"/>
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/pydantic/pydantic-original.svg" alt="pydantic" width="36" height="36"/>
</p>

- REST API design & versioning, request/response schemas, OpenAPI/Swagger documentation
- OAuth2 client-credentials auth, Keycloak token flows, personal API tokens, RBAC
- Real-time: WebSockets for live status streaming, MQTT for device telemetry

**Frontend**
<p align="left">
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/react/react-original-wordmark.svg" alt="react" width="36" height="36"/>
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/vitejs/vitejs-original.svg" alt="vite" width="36" height="36"/>
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/materialui/materialui-original.svg" alt="mui" width="36" height="36"/>
</p>

- Dashboards and ops consoles built with React, Vite and MUI
- Role-gated navigation, data tables with search/filter, live telemetry views

**Data, ML & Analytics**
<p align="left">
<img src="https://raw.githubusercontent.com/devicons/devicon/2ae2a900d2f041da66e950e4d48052658d850630/icons/pandas/pandas-original.svg" alt="pandas" width="36" height="36"/>
<img src="https://upload.wikimedia.org/wikipedia/commons/3/31/NumPy_logo_2020.svg" alt="numpy" width="36" height="36"/>
<img src="https://upload.wikimedia.org/wikipedia/commons/0/05/Scikit_learn_logo_small.svg" alt="scikit-learn" width="36" height="36"/>
<img src="https://www.vectorlogo.zone/logos/pytorch/pytorch-icon.svg" alt="pytorch" width="36" height="36"/>
<img src="https://www.vectorlogo.zone/logos/jupyter/jupyter-icon.svg" alt="jupyter" width="36" height="36"/>
</p>

- Trained ML models for AC leakage/fault diagnostics, model versioning and evaluation
- Data cleaning and normalization pipelines: multi-source merges, geo/location resolution, outlier handling
- Ad-hoc analysis in Jupyter for department-specific requests (thermal, PHM, service, quality)
- Currently deepening: **Deep Learning** and **Kalman Filters** for sensor fusion / time-series estimation

**Data Engineering & Orchestration**
<p align="left">
<img src="https://raw.githubusercontent.com/PrefectHQ/prefect-design/main/src/assets/wordmarks/wordmark-color-gradient.svg" alt="prefect" width="70" height="36"/>
</p>

- Prefect flows and tasks for scheduled jobs: batched API fetch, retry/backoff, execution-record logging
- Idempotent upserts with manual-override-aware merge logic (never clobber human-corrected data)
- Pagination-aware API clients with completeness checks (fetched vs. reported totals)

**Databases**
<p align="left">
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/mongodb/mongodb-original-wordmark.svg" alt="mongodb" width="36" height="36"/>
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/sqlite/sqlite-original.svg" alt="sqlite" width="36" height="36"/>
</p>

- MongoDB for production analytics stores (bulk upserts, execution-record collections)
- SQLite for lightweight app-local persistence

**Infrastructure & DevOps**
<p align="left">
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/nginx/nginx-original.svg" alt="nginx" width="36" height="36"/>
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/windows8/windows8-original.svg" alt="windows" width="36" height="36"/>
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/git/git-original.svg" alt="git" width="36" height="36"/>
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/github/github-original.svg" alt="github" width="36" height="36"/>
</p>

- Windows Server deployment: Nginx reverse proxy, Let's Encrypt/win-acme SSL, NSSM-managed services
- Service naming/lifecycle standards, log rotation, backup/rollback runbooks
- Git-based workflow across a multi-product monorepo, PR review, CI-less staged rollouts

<br/>

## 🌱 Currently deepening

- **Artificial Intelligence & Machine Learning** — moving beyond classical ML into broader AI-driven diagnostics and decision systems
- **Deep Learning** — neural approaches for diagnostics beyond classical ML
- **Kalman Filters** — state estimation for noisy sensor/time-series data
- **Generative AI / LLM tooling** — applying LLMs for data pipelines, agentic workflows, and internal tooling
- **Production ML ops** — model versioning, drift monitoring, rollout safety for live diagnostics
