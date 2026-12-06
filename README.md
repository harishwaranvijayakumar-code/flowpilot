# FlowPilot · [Try FlowPilot](https://flowpilot-642g.onrender.com)

![Python](https://img.shields.io/badge/Python-3.13.16%20%7C%20Django%205.2-3776AB?style=flat-square&logo=python&logoColor=white)
![Database](https://img.shields.io/badge/Database-PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Quality](https://img.shields.io/badge/CI-pytest%20%7C%20Ruff-2ea043?style=flat-square)
![Hosting](https://img.shields.io/badge/Deploy-Render%20%7C%20Neon-092E20?style=flat-square)

**FlowPilot** is a modular Django platform for GitHub-connected workflow analysis, webhook ingestion, asynchronous job execution, and repository state inspection[span_0](start_span)[span_0](end_span). Rather than conflating external event delivery with synchronous HTTP handling or mixing domain parsing into presentation code, it decomposes repository automation into distinct, testable boundaries[span_1](start_span)[span_1](end_span).

---

## Problem Formulation & Thesis

Repository automation spans asynchronous external triggers, structured workflow definitions, long-running analysis tasks, and operator inspection—each introducing distinct failure modes across network boundaries, retries, and execution lifetimes[span_2](start_span)[span_2](end_span). Coupling webhook ingestion, workflow parsing, and background execution inside a single monolithic flow obscures state transitions and complicates isolated verification[span_3](start_span)[span_3](end_span).

FlowPilot organizes these concerns into decoupled Django applications backed by persistent relational state:

```text
GitHub Events ──▶ webhooks ──▶ jobs (leased background worker) ──▶ workflow_parser
                     │                                                    │
                     ▼                                                    ▼
              github_integration ◀── PostgreSQL ──▶ dashboard (UI & membership)
```

---

## Architecture & Module Boundaries

The repository separates configuration, domain modules, background job execution, and automated quality checks:

```text
flowpilot/
├── .github/workflows/ci.yml   # Automated formatting, lint, system checks, migrations & tests
├── config/                    # Settings, URL routing, WSGI/ASGI entrypoints
├── dashboard/                 # Dashboard views and membership behavior
├── github_integration/        # GitHub app/API and repository domain logic
├── jobs/                      # Asynchronous analysis job lifecycle & worker command
├── webhooks/                  # Incoming webhook handling and delivery logic
├── workflow_parser/           # Isolated workflow-definition parsing
├── tests/                     # Automated test suite
├── docker-compose.yml         # Local service orchestration (e.g., PostgreSQL / OpenSearch)
└── Dockerfile                 # Container build definition
```

### Core Boundaries & Design Rationale
* **Modular Separation (`config`, `github_integration`, `webhooks`, `jobs`, `workflow_parser`, `dashboard`):** Isolates external integration, event ingestion, job state, workflow syntax parsing, and dashboard presentation so each layer can evolve and be tested at its own boundary.
* **Asynchronous Job Lifecycle:** Moves longer-running analysis out of request-response cycles with explicit job states and lease-bounded worker execution (`run_worker --poll-interval 1 --lease-seconds 120`).
* **Explicit State & Testability:** Keeps workflow interpretation independent of UI rendering and models job progression, errors, and database migrations explicitly.
* **Epistemic Discipline:** Distinguishes code/CI verification from end-to-end hosted execution, and avoids claiming features or guarantees beyond what the implementation and configuration establish[span_4](start_span)[span_4](end_span).

---

## Configuration & Operational Boundaries

FlowPilot externalizes runtime secrets and environment settings through environment variables (never committing `.env` or credentials)[span_5](start_span)[span_5](end_span):

| Group | Variables |
| :--- | :--- |
| Django | `DJANGO_DEBUG`, `DJANGO_SECRET_KEY`, `DJANGO_ALLOWED_HOSTS`, `DJANGO_CSRF_TRUSTED_ORIGINS` |
| PostgreSQL | `DB_ENGINE`, `POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_HOST`, `POSTGRES_PORT`, `POSTGRES_SSLMODE` |
| GitHub | `GITHUB_CLIENT_ID`, `GITHUB_CLIENT_SECRET`, `GITHUB_APP_ID`, `GITHUB_APP_PRIVATE_KEY`, `GITHUB_WEBHOOK_SECRET`, `GITHUB_API_URL`[span_6](start_span)[span_6](end_span)

### Practical & Hosting Constraints
* **Free-Tier Hosting:** Hosted on Render with Neon PostgreSQL; free web instances can spin down when idle (causing cold-start delays) and do not provide a dedicated always-on background worker unless configured separately[span_7](start_span)[span_7](end_span).
* **External & Parser Scope:** Actual GitHub permissions, webhook signature/idempotency behavior, and supported workflow syntax depend on the active configuration and parser implementation rather than documentation alone[span_8](start_span)[span_8](end_span).

---

## Local Setup, Verification & Deployment

### Local Environment (PowerShell, Python 3.13.16)
```powershell
git clone [https://github.com/harishwaranvijayakumar-code/flowpilot.git](https://github.com/harishwaranvijayakumar-code/flowpilot.git)
cd flowpilot
py -3.13 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
Copy-Item .env.example .env
docker compose up -d postgres opensearch
python manage.py migrate
python manage.py check
python manage.py runserver
```

### Background Worker & Quality Checks
```powershell
python manage.py run_worker --poll-interval 1 --lease-seconds 120
```

```powershell
ruff format --check .
ruff check .
python manage.py check
python manage.py collectstatic --noinput
python manage.py migrate --noinput
python -m pytest
```

### Production Deployment (Render + Neon)
* **Build Command:** `pip install -r requirements.txt && python manage.py collectstatic --noinput`
* **Start Command:** `python manage.py migrate --noinput && gunicorn config.wsgi:application`[span_9](start_span)[span_9](end_span)
