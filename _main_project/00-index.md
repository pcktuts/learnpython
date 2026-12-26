---
layout: page
title: Project Overview
permalink: /main-project/
nav_order: 1
---

# Main Project: HireTrack — From Business Requirement to Deployed App

This capstone teaches **how real software gets built** — not by jumping straight into code, but by walking through the exact engineering lifecycle used in companies:

```text
1. Business Requirement  (Problem, Users, User Stories, Rules — NO code!)
         ▼
2. Schema Design         (Turn nouns & rules into tables, constraints, indexes)
         ▼
3. Prototype & API Spec  (Screen flow, responsive wireframes, API contract)
         ▼
4. Backend (FastAPI)     (Migrations, Auth/RBAC, APIs, Tests)
         ▼
5. Frontend (React)      (Responsive Tailwind UI, URL filters, Dashboards)
         ▼
6. Docker & Deploy       (One-command Compose stack + Resume talking points)
```

## Build Roadmap

| Phase | Page | Deliverable |
|:------|:-----|:------------|
| **Phase 1 — Discovery** | [Business Requirements]({{ '/main-project/business-requirements/' | relative_url }}) | Raw client brief, roles, user stories, business rules & acceptance criteria |
| **Phase 2 — Database** | [Schema Design]({{ '/main-project/schema-design/' | relative_url }}) | Requirement → table mapping, ER diagram, constraints, indexes & DDL |
| **Phase 3 — Design** | [Prototype & API Design]({{ '/main-project/prototype-and-api-design/' | relative_url }}) | Screen flow, desktop/mobile wireframes, design tokens & API contract |
| **Phase 4 — Backend** | [Backend Setup & Alembic]({{ '/main-project/backend-setup-and-migrations/' | relative_url }}) | Layered FastAPI layout, SQLAlchemy 2.0 & Alembic migrations |
| **Phase 4 — Backend** | [Auth & Role-Based Access]({{ '/main-project/auth-and-rbac/' | relative_url }}) | Argon2 hashing, JWT access/refresh tokens & `require_role` |
| **Phase 4 — Backend** | [Jobs API]({{ '/main-project/jobs-api/' | relative_url }}) | Recruiter CRUD + search, multi-filter, safe sort & pagination |
| **Phase 4 — Backend** | [Applications Workflow & Stats]({{ '/main-project/applications-workflow/' | relative_url }}) | Duplicate-safe apply, status state machine & SQL stats |
| **Phase 4 — Testing** | [Testing & Security]({{ '/main-project/testing-and-security/' | relative_url }}) | `pytest` integration suite & production security checklist |
| **Phase 5 — Frontend** | [Frontend Setup & Architecture]({{ '/main-project/frontend-setup/' | relative_url }}) | Folder layout, constants, `api.js`, `useDebounce`, `AuthContext`, `App.jsx` |
| **Phase 5 — Frontend** | [Reusable UI Components]({{ '/main-project/reusable-ui-components/' | relative_url }}) | `Button`, `Input`, `Select`, `Card`, `Badge`, `Alert`, `Spinner`, `EmptyState`, `Pagination` |
| **Phase 5 — Frontend** | [Frontend: Job Board]({{ '/main-project/frontend-jobs/' | relative_url }}) | `JobCard`, `JobFilters`, URL-synced filters (`useSearchParams`) & apply flow |
| **Phase 5 — Frontend** | [Frontend: Auth & Dashboards]({{ '/main-project/frontend-dashboards/' | relative_url }}) | `Login`, `Register`, Candidate & Recruiter dashboards, `NotFoundPage` |
| **Phase 6 — Ship** | [Docker & Deploy]({{ '/main-project/docker-and-deployment/' | relative_url }}) | Dockerfiles, `docker-compose.yml`, deploy & resume bullets |

## Final Repo Structure

```text
hiretrack/
├── docs/                  # Requirements, schema diagram, wireframes, API spec
├── backend/
│   ├── alembic/
│   ├── app/
│   │   ├── core/          # config.py, security.py
│   │   ├── models/        # entities.py
│   │   ├── schemas/       # auth.py, job.py, application.py, common.py
│   │   ├── routers/       # auth.py, jobs.py, applications.py
│   │   ├── database.py
│   │   └── main.py
│   ├── tests/
│   ├── Dockerfile
│   └── requirements.txt
├── frontend/
│   ├── src/
│   │   ├── constants/     # jobOptions.js (enums, status tones & transitions)
│   │   ├── hooks/         # useDebounce.js
│   │   ├── lib/           # api.js (centralized fetch + ApiError)
│   │   ├── context/       # AuthContext.jsx
│   │   ├── components/
│   │   │   ├── ui/        # Button, Input, Select, Card, Badge, Alert, Spinner, EmptyState, Pagination
│   │   │   ├── layout/    # AppLayout, Navbar, Footer
│   │   │   ├── routing/   # ProtectedRoute
│   │   │   └── jobs/      # JobCard, JobFilters
│   │   ├── pages/         # JobsPage, JobDetailPage, Login, Register, Dashboards, NotFound
│   │   └── App.jsx
│   ├── Dockerfile
│   └── package.json
└── docker-compose.yml
```
