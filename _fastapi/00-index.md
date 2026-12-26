---
layout: page
title: FastAPI Home
permalink: /fastapi/
nav_order: 1
---

# Backend Development with FastAPI

Welcome to the **Learn Programming Malayalam (LPM) — FastAPI Tutorial**. This beginner-friendly backend guide teaches you how to build modern, production-style REST APIs from scratch using **Python 3.12+**, **FastAPI**, and **PostgreSQL**.

## How This Course Is Structured (Concept-First + Progressive Project)

Each topic is taught in **two steps**:
1. **Isolated minimal example** (10–25 lines) so you clearly understand one concept without project clutter.
2. **Applied inside a real Tasks API** that grows step by step:
   in-memory list → **raw SQL (`psycopg`)** → **SQLAlchemy 2.0 ORM** → JWT authentication → clean multi-file project with tests.

## Quick Start Command (Reference)

```powershell
# Activate your virtual environment (Windows PowerShell)
.\.venv\Scripts\Activate.ps1

# Start any FastAPI file with auto-reload
fastapi dev main.py
```

Open **http://127.0.0.1:8000/docs** to test every endpoint interactively.

## Learning Roadmap

| Day | Topics Covered |
|:----|:---------------|
| **Day 1** | Intro to APIs, HTTP Methods, Status Codes, Virtual Environments & Your First FastAPI App (`/docs`) |
| **Day 2** | Path & Query Parameters, Type Hints, Pydantic Models, Validation & Response Schemas |
| **Day 3** | Building a Complete In-Memory CRUD API, Proper Status Codes & `HTTPException` Error Handling |
| **Day 4** | Dependency Injection (`Depends`), `.env` Configuration & `pydantic-settings` |
| **Day 5** | Connecting **PostgreSQL**: **Raw SQL CRUD (`psycopg`)** first, **SQLAlchemy 2.0 ORM**, & **Pagination, Search, Filtering & Sorting** |
| **Day 6** | **Authentication**: Password Hashing (`pwdlib`), JWT Login (`pyjwt`) & Protected Routes |
| **Day 7** | Project Structure (`APIRouter`), CORS (for HTML/CSS/JS frontends), `pytest` Testing & Final Tasks API |
| **Practice** | 5 Progressive API Practice Problems with collapsible solutions |

## Prerequisites
* Basics of **Python** (functions, dictionaries, classes, type annotations from the [Python section]({{ '/' | relative_url }})).
* Basic **SQL** & local PostgreSQL setup from the [PostgreSQL section]({{ '/postgresql/' | relative_url }}).
