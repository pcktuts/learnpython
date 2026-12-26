---
layout: page
title: Project & HR Questions
permalink: /interview-prep/project-and-hr/
nav_order: 9
---

# Project Walkthrough & HR Interview Prep

Interviewers spend **30–50% of junior full-stack interviews** digging into your capstone project (**HireTrack**). Prepare crisp, confident answers!

---

### 1. "Walk me through your main project (HireTrack)."
<details markdown="1">
<summary>Show Answer (60-second pitch)</summary>

> *"I built **HireTrack**, a full-stack Job Board & Applicant Tracking System using **PostgreSQL, FastAPI, SQLAlchemy 2.0, Alembic, React, Tailwind CSS, and Docker**. It supports two roles — **candidates** who search, filter, apply once per job, and track status, and **recruiters** who manage their own listings and advance applicants through a validated workflow (`applied → shortlisted → interview → offer / rejected`). I started from business requirements, normalized the schema with indexes and `UNIQUE` constraints, built a JWT access/refresh RBAC API with pytest tests, and created a responsive React UI with URL-synced filters (`useSearchParams`) and reusable components."*

</details>

### 2. "Why did you choose FastAPI over Django?"
<details markdown="1">
<summary>Show Answer</summary>

> *"Because React already owns the frontend, I wanted a lightweight, high-performance API framework with automatic Pydantic validation, Swagger docs, and explicit control over SQL/ORM queries and auth — making the architecture transparent and easy to test."*

</details>

### 3. "How did you prevent duplicate job applications?"
<details markdown="1">
<summary>Show Answer</summary>

> *"At the **database level** using `UNIQUE (job_id, candidate_id)` inside PostgreSQL, not just a Python `if exists` check — because concurrent double-clicks can cause race conditions. FastAPI catches `IntegrityError`, rolls back the transaction, and returns `409 Conflict`."*

</details>

### 4. "What was the hardest bug or challenge you solved?"
<details markdown="1">
<summary>Show Answer</summary>

Prepare **one concrete story** using **STAR** (*Situation → Task → Action → Result*). Examples:
* Preventing SQL injection in dynamic `ORDER BY` sorting (switched to a strict `Literal` + column allowlist).
* Avoiding API spam on search typing (added a custom `useDebounce` hook + `AbortController` cleanup).
* Fixing React Router `404` on page refresh in Nginx (`try_files $uri /index.html`).

</details>

### 5. "How would you scale HireTrack to 100,000 users?"
<details markdown="1">
<summary>Show Answer</summary>

Mention 3–4 practical steps (no over-engineering):
1. Switch deep offset pagination to **cursor pagination**.
2. Add **Redis caching** for hot public job listings & rate limiting.
3. Move resumes from URLs to **S3 / object storage** with signed URLs.
4. Add **DB read replicas**, connection pooling (PgBouncer), and run multiple FastAPI workers behind Nginx / a load balancer.

</details>

### 6. "How do you keep your React code maintainable?"
<details markdown="1">
<summary>Show Answer</summary>

> *"By separating concerns: pure reusable UI primitives (`Button`, `Input`, `Select`, `Card`, `Badge`, `Pagination`), shared `constants/`, a centralized `api.js` client, custom hooks like `useDebounce`, layout & route guards, and focused feature components."*

</details>

### 7. "Tell me about yourself." (Freshers / Career Switchers)
<details markdown="1">
<summary>Show Answer (Template)</summary>

1. **Current focus:** *"I'm a full-stack Python & React developer focused on building clean, database-backed web apps."*
2. **Proof:** *"Recently I built HireTrack end to end — from requirements and PostgreSQL schema design to FastAPI, React, pytest, and Docker."*
3. **Why this role:** *"I enjoy owning features across the stack and I'm excited to contribute to a production team where I can ship reliable APIs and responsive UIs."*

</details>

### 8. Smart Questions to Ask the Interviewer
<details markdown="1">
<summary>Show Answer</summary>

* *"What does the deployment and code review workflow look like for this team?"*
* *"What would success look like for a junior developer in their first 90 days?"*
* *"Which part of the stack is the team currently improving or refactoring?"*

</details>
