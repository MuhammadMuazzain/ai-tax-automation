# R&D Tax Credit Study Platform

End-to-end platform for **R&D tax credit studies**: secure multi-tenant access, client and study management, PDF intake, extraction workflow hooks, **Qualified Research Expense (QRE)** calculation, **ReportLab** PDF deliverables, and a **React** operator UI.

---

## Owner

**Muhammad Muazzain**  
Email: [muhammadmuazzain07@gmail.com](mailto:muhammadmuazzain07@gmail.com)

---

## What the system does

### Organizations and access

- **Organizations** with slug-based identity; users belong to an org and receive **JWT** access tokens.
- **Registration and login** with **bcrypt** password hashing; tokens are used for all non-auth API calls.
- **Role-based access** (for example, the **review queue** is exposed to users with the **REVIEWER** role).

### Clients, studies, and R&D projects

- **Clients** sit under an organization; **R&D studies** are tied to a client and tax year.
- **R&D projects** and related expense inputs feed **QRE** logic; the API exposes a cross-study **projects** list for the dashboard UI.
- A **seed script** can create demo org, user, client, study, projects, and expenses for local evaluation.

### Documents and extraction pipeline

- **PDF upload** with SHA-256 checksum, storage under a configurable uploads path, and **audit** events for uploads and status changes.
- **Document lifecycle**: uploaded → extracting → review / approved / sent back, with guarded status transitions.
- Each upload can enqueue an **extraction run** record (provider, model, chain name) so a future worker can populate **extracted fields**; the review API is structured to attach fields per document once available.

### QRE calculation and study summaries

- **Per-study QRE calculation** aggregates project-level expenses, applies study assumptions, persists totals and **estimated credit**, and stores structured **calculation details** (JSON) on the study.
- **Study list** and **summary** endpoints return tax year, status, totals, method used, and calculation metadata for reporting and UI.

### PDF reports and downloads

- **Report generation** creates a **PdfReport** row, renders a study PDF with **ReportLab**, stores the file on disk, and records checksum and paths.
- **Signed download URLs** (time-limited tokens) allow safe sharing of **GET /reports/{id}/download** without exposing long-lived secrets in links.
- **Report listing** includes status, checksum, and a ready-to-use download path when generation succeeds.

### Web application

- **Vite + React + TypeScript** SPA with **Tailwind CSS**, **React Router**, and **TanStack Query**.
- **JWT in memory** (auth context) with login flow and protected layout.
- **Pages**: dashboard, document upload, projects overview, reviewer queue, reports (list and generate flow).
- Shared UI patterns: navigation bar, status badges, confidence-style indicators where applicable.

### API surface (authenticated unless noted)

| Area | Endpoints |
|------|-----------|
| Core | `GET /`, `GET /health` |
| Auth | `POST /auth/register`, `POST /auth/login` |
| Documents | `POST /documents/upload`, `GET /documents`, `GET /documents/{id}`, `PATCH /documents/{id}/status` |
| Studies | `GET /studies`, `GET /studies/{id}/calculate`, `GET /studies/{id}/summary` |
| Reports | `GET /reports`, `POST /reports/generate/{study_id}`, `GET /reports/{id}/download?token=…` |
| Projects | `GET /projects` |
| Review | `GET /review/queue` (REVIEWER role) |

Responses follow a consistent **`{ data, error, meta }`** shape with centralized exception handling.

### Infrastructure

- **Docker Compose** brings up **PostgreSQL** and the **FastAPI** API service with mounted storage for uploads and generated PDFs.
- **Alembic** migrations for the relational schema; **async SQLAlchemy** with **asyncpg**.

---

## Tech stack

| Layer | Choices |
|-------|---------|
| Backend | FastAPI, Pydantic settings, async SQLAlchemy, Alembic |
| Database | PostgreSQL |
| Auth | JWT (python-jose), bcrypt |
| PDF | ReportLab; signed links via itsdangerous |
| Frontend | React 18, Vite, TypeScript, Tailwind CSS, React Query, React Router |
| Ops | Docker, docker-compose |

---

## Quick start (Docker)

1. Copy environment template and adjust secrets:

   ```bash
   cp .env.example .env
   ```

2. Start services:

   ```bash
   docker-compose up -d
   ```

3. Seed demo data (idempotent):

   ```bash
   docker-compose run --rm api poetry run python -m scripts.seed
   ```

4. Run the web app locally:

   ```bash
   cd apps/web
   npm install
   npm run dev
   ```

### Demo login (after seed)

- **Org slug**: `demo`
- **Email**: `admin@demo.com`
- **Password**: `demo1234`

---

## Repository layout

```
rd-tax-credit-platform/
  apps/
    api/                 # FastAPI service (routes, models, QRE, PDF, auth)
    web/                 # React SPA
  scripts/               # e.g. scripts.seed
  docker-compose.yml
  storage/               # uploads & reports (local / mounted volume)
```

---

## Screenshots

Place captures under `docs/screenshots/` when available, for example:

- `docs/screenshots/dashboard.png`
- `docs/screenshots/upload.png`
- `docs/screenshots/reports.png`

---

## License and contact

For licensing, collaborations, or support regarding this platform, contact **Muhammad Muazzain** at **muhammadmuazzain07@gmail.com**.
