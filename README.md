# FlowPilot · [Try FlowPilot](https://flowpilot-642g.onrender.com)

[![CI](https://img.shields.io/badge/FlowPilot%20CI-passing-2ea44f?style=for-the-badge&logo=githubactions&logoColor=white)](https://github.com/harishwaranvijayakumar-code/flowpilot)
[![Python](https://img.shields.io/badge/Python-3.13.16-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Backend](https://img.shields.io/badge/Backend-Django%205.2-092E20?style=for-the-badge&logo=django&logoColor=white)](https://www.djangoproject.com/)
[![Worker](https://img.shields.io/badge/Worker-Lease--Based-E34F26?style=for-the-badge&logo=celery&logoColor=white)](https://github.com/harishwaranvijayakumar-code/flowpilot)
[![Database](https://img.shields.io/badge/Database-PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Quality](https://img.shields.io/badge/Quality-Ruff%20%2B%20pytest-D7FF64?style=for-the-badge&logo=ruff&logoColor=black)](https://docs.astral.sh/ruff/)

**FlowPilot** is a GitHub-connected workflow analysis control plane that ingests repository webhook events, parses automation definitions, executes asynchronous analysis jobs via lease-backed workers, and exposes execution state through an operational dashboard.

> **Deployment Topology Note:** The live demo runs on Render's free web-service tier backed by Neon PostgreSQL. Expect cold-start latency after periods of inactivity, and note that free-tier web instances do not provision a dedicated always-on background worker daemon unless run separately.

---

## 1. Problem Formulation: Asynchronous Control Plane for Repository Automation

Inspecting CI/CD and repository automation spans external event delivery, structural configuration parsing, and long-running execution that cannot safely block synchronous HTTP request-response cycles:

```text
GitHub Event ──► Webhook Boundary ──► PostgreSQL Job Queue ──► Lease Worker ──► Workflow Parser
                     (Ack < 1s)          (Durable State)       (120s Lease)      (Isolated AST)
```

FlowPilot decomposes these responsibilities across isolated Django applications rather than coupling external network I/O and heavy analysis to dashboard views:

* **Bounded Webhook Ingestion:** External GitHub deliveries arrive independently of user sessions and require signature verification, payload validation, and idempotent persistence prior to asynchronous dispatch.
* **Lease-Based Job Execution:** Long-running workflow analyses execute out-of-band via a polling worker (`--poll-interval 1 --lease-seconds 120`), preventing HTTP timeouts and enabling recovery if a worker crashes mid-execution.
* **Decoupled Structural Parsing:** Workflow definitions are parsed as structured configurations inside `workflow_parser`, isolating grammar rules and static checks from ORM models and HTML templates.

---

## 2. System Architecture & Module Boundaries

FlowPilot separates ingress, persistence, background execution, and presentation into six bounded modules:

```text
  ┌──────────────────────────┐       ┌──────────────────────────┐
  │       GitHub API &       │──────►│    github_integration    │
  │     Webhook Deliveries   │       │  (App & Repo Metadata)   │
  └────────────┬─────────────┘       └──────────────────────────┘
               │
               ▼
  ┌──────────────────────────┐       ┌──────────────────────────┐
  │         webhooks         │──────►│        PostgreSQL        │
  │ (Validation & Delivery)  │       │   (Neon / Local Docker)  │
  └──────────────────────────┘       └────────────┬─────────────┘
                                                  │
               ┌──────────────────────────────────┴──────────────────────────────────┐
               ▼                                                                     ▼
  ┌──────────────────────────┐                                          ┌──────────────────────────┐
  │           jobs           │                                          │        dashboard         │
  │  (Lease Worker & State)  │                                          │ (Operational Visibility) │
  └────────────┬─────────────┘                                          └──────────────────────────┘
               │
               ▼
  ┌──────────────────────────┐
  │     workflow_parser      │
  │ (Isolated Rule Engine)   │
  └──────────────────────────┘
```

### Module Responsibilities

| Module | Architectural Role |
| :--- | :--- |
| `config` | Centralized Django settings, WSGI/ASGI entrypoints, and URL routing. |
| `github_integration` | GitHub App/OAuth metadata, installation state, and repository domain models. |
| `webhooks` | Ingress boundary for external GitHub events, payload validation, and delivery persistence. |
| `jobs` | Asynchronous job state machine (`queued`, `processing`, `completed`, `failed`) and lease-based CLI worker. |
| `workflow_parser` | Pure domain parser for inspecting repository automation files independent of HTTP state. |
| `dashboard` | Operator-facing views for inspecting repositories, deliveries, memberships, and job telemetry. |

### Repository Layout

```text
flowpilot/
├── .github/workflows/ci.yml       # Automated Ruff + Django check + pytest pipeline
├── config/                        # Settings, URLs, WSGI/ASGI entrypoints
├── dashboard/                     # Operational UI views and membership models
├── github_integration/            # GitHub App/client models and integration logic
├── jobs/                          # Job models and run_worker management command
├── webhooks/                      # Webhook endpoints and delivery persistence
├── workflow_parser/               # Standalone workflow definition parser
├── tests/                         # Unit and integration test suite
├── docker-compose.yml             # Local PostgreSQL and OpenSearch services
├── pyproject.toml                 # Ruff and tool configuration
└── .python-version                # Pinned runtime (3.13.16)
```

---

## 3. Correctness Invariants & Security Guardrails

* **Ingress-Execution Decoupling:** Webhook handlers persist delivery state and enqueue jobs without executing blocking workflow analysis inline.
* **Bounded Worker Leases:** Workers claim pending jobs with explicit lease durations (`--lease-seconds 120`) so crashed or stalled workers do not permanently wedge queue progression.
* **Transport & Origin Hardening:** Production deployments enforce `DJANGO_DEBUG=False`, explicit `DJANGO_ALLOWED_HOSTS`, `DJANGO_CSRF_TRUSTED_ORIGINS`, and SSL-encrypted PostgreSQL connections (`POSTGRES_SSLMODE`).
* **Zero-Secret Source Control:** All Django keys, database credentials, GitHub App private keys, and webhook secrets are injected strictly via environment variables.

---

## 4. Verification & CI Pipeline

Automated quality gates are enforced via `.github/workflows/ci.yml` using **Ruff** for formatting/linting and **pytest** (`pytest-django`) for unit and integration verification across parser boundaries, webhook validation, job transitions, and database migrations.

```powershell
# Run full local CI validation sequence
ruff format --check .
ruff check .
python manage.py check
python manage.py migrate --noinput
python -m pytest
```

---

## 5. Local Development & Deployment

### Local Setup (Windows PowerShell)

```powershell
git clone [https://github.com/harishwaranvijayakumar-code/flowpilot.git](https://github.com/harishwaranvijayakumar-code/flowpilot.git)
cd flowpilot
py -3.13 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
Copy-Item .env.example .env
```

Start local backing infrastructure (`postgres` and `opensearch`) and initialize the schema:

```powershell
docker compose up -d postgres opensearch
python manage.py migrate
python manage.py check
```

Run the web server and lease-based background worker in separate terminals:

```powershell
# Terminal 1: Django web server
python manage.py runserver

# Terminal 2: Background analysis worker
python manage.py run_worker --poll-interval 1 --lease-seconds 120
```

### Production Deployment (Render + Neon)

* **Build Command:** `pip install -r requirements.txt && python manage.py collectstatic --noinput`
* **Start Command:** `python manage.py migrate --noinput && gunicorn config.wsgi:application`

| Variable Group | Environment Variables |
| :--- | :--- |
| **Django Core** | `DJANGO_DEBUG`, `DJANGO_SECRET_KEY`, `DJANGO_ALLOWED_HOSTS`, `DJANGO_CSRF_TRUSTED_ORIGINS` |
| **PostgreSQL** | `DB_ENGINE`, `POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_HOST`, `POSTGRES_PORT`, `POSTGRES_SSLMODE` |
| **GitHub App / OAuth** | `GITHUB_CLIENT_ID`, `GITHUB_CLIENT_SECRET`, `GITHUB_APP_ID`, `GITHUB_APP_PRIVATE_KEY`, `GITHUB_WEBHOOK_SECRET`, `GITHUB_API_URL` |

---

## 6. Operational Constraints

* **Worker Process Availability:** Asynchronous job progression requires an active `run_worker` process; on single-instance free web tiers without a background worker service, queued jobs remain pending until a worker polls the database.
* **GitHub App Alignment:** End-to-end webhook and repository sync flows require matching callback URLs, webhook secrets, and repository permissions between the GitHub App configuration and deployed host environment.
* **Parser Grammar Scope:** Supported workflow syntax and static analysis rules are bounded strictly by the definitions implemented and tested inside `workflow_parser`.
