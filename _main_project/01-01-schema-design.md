---
layout: page
title: Schema Design
permalink: /main-project/schema-design/
nav_order: 3
---

# Phase 2: From Business Requirements → Database Schema

Now let's **translate every requirement** from [Phase 1: Business Requirements]({{ '/main-project/business-requirements/' | relative_url }}) directly into a normalized **PostgreSQL** schema.

## 1. Requirement → Design Mapping Table

| Business Rule (from Phase 1) | Database Decision |
|:-----------------------------|:------------------|
| Users sign up as `candidate` or `recruiter` | `users` table with `role CHECK (role IN ('candidate', 'recruiter'))` |
| No duplicate emails | `email VARCHAR(120) NOT NULL UNIQUE` |
| Recruiters post multiple jobs | `jobs.recruiter_id REFERENCES users(id)` (**1:N**) |
| Valid salary range | `CHECK (salary_max IS NULL OR salary_min IS NULL OR salary_max >= salary_min)` |
| Allowed job types only | `CHECK (job_type IN ('full-time', 'part-time', 'internship', 'remote'))` |
| Candidates apply to many jobs; jobs receive many applications | Bridge table **`applications`** (**M:N** resolved into two 1:N links!) |
| No duplicate applications per job | `UNIQUE (job_id, candidate_id)` |
| Fixed hiring stages | `CHECK (status IN ('applied', 'shortlisted', 'interview', 'offer', 'rejected'))` |
| Fast public job search/filter/sort | Composite & single indexes on `(is_open, created_at DESC)`, `location`, `job_type` |

## 2. Entity-Relationship (ER) Diagram

```text
┌──────────────────┐         1 : N          ┌──────────────────┐
│      users       │───────────────────────►│       jobs       │
├──────────────────┤  (posts as recruiter)  ├──────────────────┤
│ PK id            │                        │ PK id            │
│    full_name     │                        │ FK recruiter_id  │
│ UQ email         │                        │    title         │
│    hashed_pass   │                        │    company_name  │
│    role          │                        │    location      │
│    created_at    │                        │    job_type      │
└────────┬─────────┘                        │    salary_min    │
         │                                  │    salary_max    │
         │ 1 : N                            │    description   │
         │ (applies as candidate)           │    is_open       │
         │                                  │    created_at    │
         ▼                                  └────────┬─────────┘
┌────────────────────────────────────────────────────┴─────────┐
│                        applications                          │
├──────────────────────────────────────────────────────────────┤
│ PK id                                                        │
│ FK job_id       (UNIQUE with candidate_id)                   │
│ FK candidate_id (UNIQUE with job_id)                         │
│    resume_url                                                │
│    cover_note                                                │
│    status       (default 'applied')                          │
│    applied_at                                                │
└──────────────────────────────────────────────────────────────┘
```

## 3. PostgreSQL Schema DDL (Design Reference)

Note
{: .label .label-blue }
**Do not run these `CREATE TABLE` statements manually.** In this project, we create only the empty database (`CREATE DATABASE hiretrack_db;`) and let **SQLAlchemy 2.0 ORM models + Alembic** generate every table, constraint, and index in [Phase 4.1]({{ '/main-project/backend-setup-and-migrations/' | relative_url }}). Use this SQL strictly as a blueprint to understand the schema first.

```sql
CREATE DATABASE hiretrack_db;
```

Connect to `hiretrack_db` (`\c hiretrack_db` in `psql`):

```sql
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    full_name VARCHAR(100) NOT NULL,
    email VARCHAR(120) NOT NULL UNIQUE,
    hashed_password VARCHAR(255) NOT NULL,
    role VARCHAR(20) NOT NULL CHECK (role IN ('candidate', 'recruiter')),
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE jobs (
    id SERIAL PRIMARY KEY,
    title VARCHAR(150) NOT NULL,
    company_name VARCHAR(120) NOT NULL,
    location VARCHAR(100) NOT NULL,
    job_type VARCHAR(20) NOT NULL CHECK (job_type IN ('full-time', 'part-time', 'internship', 'remote')),
    salary_min INT CHECK (salary_min IS NULL OR salary_min >= 0),
    salary_max INT CHECK (salary_max IS NULL OR salary_max >= 0),
    description TEXT NOT NULL,
    is_open BOOLEAN NOT NULL DEFAULT TRUE,
    recruiter_id INT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    CHECK (salary_max IS NULL OR salary_min IS NULL OR salary_max >= salary_min)
);

CREATE TABLE applications (
    id SERIAL PRIMARY KEY,
    job_id INT NOT NULL REFERENCES jobs(id) ON DELETE CASCADE,
    candidate_id INT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    resume_url VARCHAR(500) NOT NULL,
    cover_note TEXT,
    status VARCHAR(20) NOT NULL DEFAULT 'applied'
        CHECK (status IN ('applied', 'shortlisted', 'interview', 'offer', 'rejected')),
    applied_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE (job_id, candidate_id)
);

CREATE INDEX idx_jobs_recruiter ON jobs(recruiter_id);
CREATE INDEX idx_jobs_open_created ON jobs(is_open, created_at DESC);
CREATE INDEX idx_jobs_location ON jobs(location);
CREATE INDEX idx_jobs_type ON jobs(job_type);
CREATE INDEX idx_applications_job ON applications(job_id);
CREATE INDEX idx_applications_candidate ON applications(candidate_id);
```

## 4. SQL → SQLAlchemy 2.0 ORM Cheat Sheet

When you move to [Phase 4.1]({{ '/main-project/backend-setup-and-migrations/' | relative_url }}), notice every single SQL line maps 1-to-1 into Python:

| PostgreSQL SQL | SQLAlchemy 2.0 ORM (`app/models/entities.py`) |
|:---------------|:----------------------------------------------|
| `CREATE TABLE users (...)` | `class User(Base): __tablename__ = "users"` |
| `id SERIAL PRIMARY KEY` | `id: Mapped[int] = mapped_column(primary_key=True)` |
| `VARCHAR(120) NOT NULL UNIQUE` | `String(120), unique=True, nullable=False` |
| `INT` (optional/nullable) | <code>Mapped[int &#124; None] = mapped_column(Integer)</code> |
| `BOOLEAN NOT NULL DEFAULT TRUE` | `Mapped[bool] = mapped_column(Boolean, default=True, nullable=False)` |
| `TIMESTAMPTZ DEFAULT NOW()` | `Mapped[datetime] = mapped_column(DateTime(timezone=True), server_default=func.now())` |
| `REFERENCES users(id) ON DELETE CASCADE` | `ForeignKey("users.id", ondelete="CASCADE")` |
| `UNIQUE (job_id, candidate_id)` | `UniqueConstraint("job_id", "candidate_id", name="uq_job_candidate")` |
| `CHECK (role IN (...))` | `CheckConstraint("role IN (...)", name="ck_users_role")` |
| `CREATE INDEX idx_name ON ...` | `index=True` or `Index("idx_name", "col1", "col2")` |

## Key Design Decisions (Great for Interviews!)
* **Why enforce `UNIQUE(job_id, candidate_id)` in PostgreSQL?** If a user double-clicks **Submit** at the exact same millisecond, Python `if exists` checks can race — the database constraint **never** fails.
* **Why `TIMESTAMPTZ` instead of `TIMESTAMP`?** Stores timezone-aware timestamps safely for global users.
* **Why separate `users` instead of `candidates` + `recruiters` tables?** Both share authentication (`email`, `hashed_password`, `login`) — one `users` table with `role` keeps JWT auth simple and avoids duplicate login logic.

Next, before writing any backend or React code, let's design the **UI wireframes and API contract** in [Phase 3: Prototype & API Design]({{ '/main-project/prototype-and-api-design/' | relative_url }}).
