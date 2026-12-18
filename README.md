<h1 align="center">Ecozen — Data & Analytics Engineering</h1>
<h3 align="center">Telemetry Pipelines, Diagnostic ML, Operations Platforms & Production APIs</h3>

Engineering workspace powering Ecozen's **Ecofrost**, **Ecozen GTI**, **Ecozen AC**, and **SAP** data ecosystems — from scheduled telemetry pipelines and fault-diagnostic ML models to full-stack operations platforms and real-time device dashboards.

<br/>

## 🔭 Core Platforms & Developments

- **Ecofrost Ops Hub** — full-stack lifecycle operations platform (orders, RBAC, personal API tokens, 10 department workspaces, mobile/site companion apps, and live data migrations).
- **Ecofrost V4 Dashboard** — role-gated real-time telemetry monitoring, full-catalog data explorer, and Modbus RTU device controls over EMQX MQTT.
- **Ecofrost Analytics Dashboard** — fleet intelligence, daily aggregated system analytics, A4 PDF performance reporting, and operational alerting.
- **Solar AC Diagnostics API (`Ecozen_AC`)** — ML and thermal-equation-based refrigerant charge & gas leakage diagnostics served over REST, WebSocket, and MQTT.
- **Cold Storage & GTI Pipelines** — scheduled Prefect flows for system sync, daily performance stats, trip/fault detection, alerting, and automated reporting across deployed fleets.
- **SAP Pipeline & Extraction API** — 3-tier SAP data pipeline health monitoring (`raw_sap` → `control_sap` → API) and FastAPI extraction service backed by PostgreSQL.
- **Zero First Year Failure Initiative** — reliability analytics aimed at detecting equipment anomalies before first-year field failures.
- **Production Infrastructure** — Windows EC2 gateway running Nginx (reverse proxy + Let's Encrypt SSL) and NSSM-managed FastAPI & Prefect services.

<br/>

## 🧰 Tech Stack

**Languages**
<p align="left">
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/python/python-original.svg" alt="python" width="36" height="36"/>
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/typescript/typescript-original.svg" alt="typescript" width="36" height="36"/>
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/javascript/javascript-original.svg" alt="javascript" width="36" height="36"/>
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/powershell/powershell-original.svg" alt="powershell" width="36" height="36"/>
</p>

**Backend & APIs**
<p align="left">
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/fastapi/fastapi-original.svg" alt="fastapi" width="36" height="36"/>
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/pydantic/pydantic-original.svg" alt="pydantic" width="36" height="36"/>
</p>

- Versioned REST APIs (`/api/v1/`), Pydantic request/response schemas, and OpenAPI/Swagger documentation
- JWT + `httpOnly` cookie auth, rotating refresh tokens, Keycloak/OpenID integration, personal API tokens, and multi-layer RBAC
- Real-time streaming via WebSockets and device command/telemetry integration via EMQX MQTT & Modbus RTU

**Frontend & Mobile**
<p align="left">
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/react/react-original-wordmark.svg" alt="react" width="36" height="36"/>
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/vitejs/vitejs-original.svg" alt="vite" width="36" height="36"/>
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/materialui/materialui-original.svg" alt="mui" width="36" height="36"/>
</p>

- Web dashboards and internal ops consoles built with React, TypeScript, Vite, MUI, ECharts, Leaflet, and TanStack
- Expo / React Native mobile & site-engineer apps with biometric lock, offline sync queue, GPS, and camera capture

**Data, ML & Analytics**
<p align="left">
<img src="https://raw.githubusercontent.com/devicons/devicon/2ae2a900d2f041da66e950e4d48052658d850630/icons/pandas/pandas-original.svg" alt="pandas" width="36" height="36"/>
<img src="https://upload.wikimedia.org/wikipedia/commons/3/31/NumPy_logo_2020.svg" alt="numpy" width="36" height="36"/>
<img src="https://upload.wikimedia.org/wikipedia/commons/0/05/Scikit_learn_logo_small.svg" alt="scikit-learn" width="36" height="36"/>
<img src="https://www.vectorlogo.zone/logos/jupyter/jupyter-icon.svg" alt="jupyter" width="36" height="36"/>
</p>

- Trained ML models and profile-based thermal/refrigerant equations for AC fault & leakage diagnostics
- Telemetry normalization pipelines: multi-source joins, geo/weather enrichment, gap detection, and outlier handling
- Department-level ad-hoc analysis in Jupyter (Thermal, PHM, Service, Quality, Electrical, T&V)

**Data Engineering & Orchestration**
<p align="left">
<img src="https://raw.githubusercontent.com/PrefectHQ/prefect-design/main/src/assets/wordmarks/wordmark-color-gradient.svg" alt="prefect" width="70" height="36"/>
</p>

- Prefect flows and Windows workers for scheduled ETL, batched API ingestion, retry/backoff, and execution logging
- Idempotent upserts with manual-override-aware merge logic and pagination completeness checks

**Databases & Storage**
<p align="left">
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/mongodb/mongodb-original-wordmark.svg" alt="mongodb" width="36" height="36"/>
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/postgresql/postgresql-original.svg" alt="postgresql" width="36" height="36"/>
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/sqlite/sqlite-original.svg" alt="sqlite" width="36" height="36"/>
</p>

- **MongoDB** for production telemetry, analytics, and operational stores
- **PostgreSQL** for SAP ERP warehouse (`raw_sap` / `staging_sap` / `mart_sap`) and SAP Extraction API
- **SQLite** for app-local persistence and snapshot recovery; **AWS S3** for media and artifacts

**Infrastructure & Operations**
<p align="left">
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/nginx/nginx-original.svg" alt="nginx" width="36" height="36"/>
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/windows8/windows8-original.svg" alt="windows" width="36" height="36"/>
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/git/git-original.svg" alt="git" width="36" height="36"/>
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/github/github-original.svg" alt="github" width="36" height="36"/>
</p>

- Windows EC2 deployment with Nginx reverse proxy, Let's Encrypt (`win-acme`) SSL, and NSSM-managed services
- Standardized service naming, structured runbooks, and monorepo boundaries across shared, product, and app layers

<br/>

## 🌱 Engineering Focus

- **Reliability & Predictive Diagnostics** — catching equipment degradation and sensor anomalies ahead of field failures
- **Unified Fleet Observability** — consolidating Cold Storage, GTI, Solar AC, and SAP health into actionable dashboards and alerts
- **Production ML Ops & Automation** — safe rollouts, drift monitoring, and AI-assisted internal engineering workflows
