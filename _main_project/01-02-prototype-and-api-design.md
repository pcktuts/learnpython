---
layout: page
title: Prototype & API Design
permalink: /main-project/prototype-and-api-design/
nav_order: 4
---

# Phase 3: Prototype (Wireframes) & API Contract

Before coding, design **two things**:
1. **Low-fidelity responsive wireframes** (so you know every screen, state, and mobile layout).
2. **API Contract** (so backend and frontend agree on exact URLs, payloads, and status codes — and can even be built in parallel!).

---

## 1. Screen Flow Map

```text
  [ /  Job Board ] ──► [ /jobs/:id  Job Detail + Apply Form ]
         │
         ├──► [ /login ] ◄──► [ /register (pick Candidate / Recruiter) ]
         │
         ├──► (Candidate) [ /applications  My Applications ]
         │
         └──► (Recruiter) [ /recruiter     Stats + My Jobs + Applicants ]
```

---

## 2. Responsive UI Prototypes

### A. Job Board (`/`) — Desktop & Mobile

![HireTrack Job Board responsive desktop and mobile prototype with LPM watermark]({{ '/assets/images/hiretrack-job-board.jpg' | relative_url }})

*Desktop (`>= 1024px`) shows a left filter sidebar alongside a 2-column card grid; mobile (`360px+`) collapses the navbar into a **Menu** button and stacks filters above single-column cards.*

### B. Job Detail & Apply (`/jobs/:id`)

![HireTrack Job Detail and Apply page prototype with LPM watermark]({{ '/assets/images/hiretrack-job-detail.jpg' | relative_url }})

*The **Apply for this Role** card is shown only to authenticated **candidates** on open jobs.*

### C. Recruiter Dashboard (`/recruiter`)

![HireTrack Recruiter Dashboard prototype with KPI cards and applicants table with LPM watermark]({{ '/assets/images/hiretrack-recruiter-dashboard.jpg' | relative_url }})

*Top KPI cards display PostgreSQL aggregated stats; the applicants table uses `overflow-x: auto` on mobile so it never breaks the viewport.*

*(Every screen must handle **4 UI states**: Loading, Error, Empty, and Success!)*

---

## 3. Simple Design System (Tokens)

| Token | Tailwind Class | Usage |
|:------|:---------------|:------|
| Primary | `indigo-600` / `hover:indigo-700` | Logo, primary CTA buttons, links |
| Neutral Canvas | `gray-50` / `white` | Page background & cards |
| `applied` | `bg-gray-100 text-gray-800` | Status badge |
| `shortlisted` | `bg-blue-100 text-blue-800` | Status badge |
| `interview` | `bg-amber-100 text-amber-800` | Status badge |
| `offer` | `bg-green-100 text-green-800` | Status badge |
| `rejected` | `bg-red-100 text-red-800` | Status badge |

---

## 4. API Contract (Agreed Before Coding!)

| User Story | Method & Endpoint | Auth / Role | Success | Key Error Codes |
|:-----------|:------------------|:------------|:--------|:----------------|
| Sign up | `POST /auth/register` | Public | `201` | `409` duplicate email, `422` validation |
| Sign in | `POST /auth/login` | Public | `200` (tokens) | `401` invalid credentials |
| Refresh token | `POST /auth/refresh` | Public (refresh token) | `200` (tokens) | `401` expired/invalid |
| Current user | `GET /auth/me` | Any logged-in | `200` | `401` missing/expired |
| List/search jobs | `GET /jobs/` | Public | `200` (`Page[JobOut]`) | `422` invalid filter/sort |
| Job detail | `GET /jobs/{id}` | Public | `200` | `404` missing |
| My posted jobs | `GET /jobs/mine` | `recruiter` | `200` | `401`/`403` |
| Create job | `POST /jobs/` | `recruiter` | `201` | `403` if candidate, `422` bad salary range |
| Update / close job | `PATCH /jobs/{id}` | `recruiter` (owner) | `200` | `403` not owner, `404` |
| Delete job | `DELETE /jobs/{id}` | `recruiter` (owner) | `204` | `403` not owner, `404` |
| Apply to job | `POST /jobs/{id}/apply` | `candidate` | `201` | `404` closed/missing, `409` duplicate |
| My applications | `GET /applications/me` | `candidate` | `200` | `401`/`403` |
| Withdraw | `DELETE /applications/{id}` | `candidate` (owner) | `204` | `403` not owner, `404` |
| Job applicants | `GET /jobs/{id}/applications` | `recruiter` (owner) | `200` | `403` not owner, `404` |
| Update status | `PATCH /applications/{id}/status` | `recruiter` (owner) | `200` | `400` invalid transition, `403` |
| Hiring stats | `GET /recruiter/stats` | `recruiter` | `200` | `401`/`403` |

---

Now that **Requirements**, **Schema**, **Wireframes**, and the **API Contract** are crystal clear — let's write code! Move to [Phase 4: Backend Setup & Alembic]({{ '/main-project/backend-setup-and-migrations/' | relative_url }}).
