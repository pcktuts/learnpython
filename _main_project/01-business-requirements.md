---
layout: page
title: Business Requirements
permalink: /main-project/business-requirements/
nav_order: 2
---

# Phase 1: Business Requirements (No Code Yet!)

In real jobs, you are **never** handed SQL tables or API endpoints on Day 1. You are handed a **business problem** from a client or product manager.

---

## 1. The Client Brief

> *"Small and mid-size tech companies currently collect job applications over email and spreadsheets. Candidates lose track of what they applied for, and recruiters accidentally email rejected candidates or lose track of shortlisted applicants.*
>
> *We want a web platform called **HireTrack** where companies can post open roles, candidates can easily search and apply online, and recruiters can manage each applicant's hiring stage in one clean place — usable on both mobile phones and laptops."*

---

## 2. Scope: What's In vs Out (v1)

Defining **out of scope** prevents endless scope creep!

| In Scope (v1 MVP) | Out of Scope (Future v2) |
|:------------------|:-------------------------|
| Public job browsing, search, filter, sort & pagination | Direct messaging / chat |
| Accounts with 2 roles: `candidate` & `recruiter` | Email / SMS notifications |
| Recruiters post, edit, close, or delete **their own** jobs | File upload storage on S3 (v1 uses Resume URL) |
| Candidates apply once per job, view & withdraw applications | Payment / featured job billing |
| Recruiters move applicants through hiring stages & view basic stats | Company team seats / multi-recruiter orgs |

---

## 3. Actors & User Stories

Break the brief into testable **User Stories** (`As a <role>, I want to <action>, so that <value>`):

### Visitor (Not Logged In)
* **US-1:** As a visitor, I want to search open jobs by keyword and filter by location or job type so that I find relevant roles quickly.
* **US-2:** As a visitor, I want to sort jobs (newest, highest salary, title) and browse page by page so the page loads fast.
* **US-3:** As a visitor, I want to share a link to my filtered search results so friends or teammates see the exact same listings.
* **US-4:** As a visitor, I want to sign up as either a **Candidate** or a **Recruiter**.

### Candidate
* **US-5:** As a candidate, I want to apply to an open job with my resume link and optional cover note.
* **US-6:** As a candidate, I want to see all my submitted applications and their current status in one dashboard.
* **US-7:** As a candidate, I want to withdraw an application I submitted by mistake.

### Recruiter
* **US-8:** As a recruiter, I want to create, edit, close, or delete **only my own** job postings.
* **US-9:** As a recruiter, I want to see every applicant who applied to one of my jobs.
* **US-10:** As a recruiter, I want to move an applicant through hiring stages and see summary hiring counts (posted jobs, total applications, offers).

---

## 4. Business Rules & Edge Cases

Before designing tables, write down **every rule that must never break**:

1. **Unique email:** No two accounts can share the same email address (case-insensitive).
2. **Role separation:** A `candidate` cannot post jobs or view another person's applicants; a `recruiter` cannot apply to jobs.
3. **Ownership:** Recruiter A can **never** edit, delete, or view applicants for Recruiter B's jobs.
4. **No closed-job applications:** Candidates cannot apply once a job is marked closed.
5. **No duplicate applications:** A candidate can apply to the **same job at most once**.
6. **Valid salary range:** If both minimum and maximum salary are provided, `salary_max >= salary_min`.
7. **Valid hiring workflow:** Applications start as `applied` and can **only** move forward or to `rejected`:
   ```text
   applied ──► shortlisted ──► interview ──► offer
      │             │              │
      └─────────────┴──────────────┴──► rejected
   ```
   *(Once `offer` or `rejected`, status cannot jump backward!)*
8. **Responsive access:** Everything must work cleanly on phone screens (`360px+`) and desktop monitors.

---

## 5. Acceptance Criteria Example (Given / When / Then)

> **Story US-5 (Apply to Job):**
> * **Given** I am logged in as a `candidate` and Job #4 is open, **When** I submit a valid resume URL, **Then** my application is saved with status `applied`.
> * **Given** I already applied to Job #4, **When** I try applying again, **Then** the system rejects it with a clear message (*"You already applied to this job"*).

---

### Student Exercise (Before Moving to Phase 2)
Read the business rules above and try on paper to:
1. List the **main nouns** (candidate entities/tables).
2. Sketch which relationships are **1:N**.
3. Write down **3 rules** that the database itself should enforce.

When ready, move to [Phase 2: Schema Design]({{ '/main-project/schema-design/' | relative_url }})!
