---
layout: page
title: Testing & Security
permalink: /main-project/testing-and-security/
nav_order: 9
---

# Phase 4.5: Automated Testing (`pytest`) & Security Checklist

Hiring managers love seeing **real automated tests** covering auth, RBAC, and business rules — not just "tested manually in browser."

## 1. Test Fixtures (`tests/conftest.py`)

Uses an isolated SQLite in-memory database (or a dedicated PostgreSQL test database) via `app.dependency_overrides`:

```python
import pytest
from fastapi.testclient import TestClient
from sqlalchemy import create_engine
from sqlalchemy.orm import sessionmaker
from sqlalchemy.pool import StaticPool

from app.database import Base, get_db
from app.main import app

engine = create_engine(
    "sqlite://",
    connect_args={"check_same_thread": False},
    poolclass=StaticPool,
)
TestingSession = sessionmaker(bind=engine, autoflush=False, autocommit=False)


@pytest.fixture()
def client():
    Base.metadata.create_all(bind=engine)

    def override_get_db():
        db = TestingSession()
        try:
            yield db
        finally:
            db.close()

    app.dependency_overrides[get_db] = override_get_db
    with TestClient(app) as c:
        yield c
    app.dependency_overrides.clear()
    Base.metadata.drop_all(bind=engine)
```

## 2. Core Integration Tests (`tests/test_hiretrack.py`)

```python
def auth_headers(client, email, password, role, name="Test User"):
    client.post(
        "/auth/register",
        json={"full_name": name, "email": email, "password": password, "role": role},
    )
    res = client.post("/auth/login", data={"username": email, "password": password})
    assert res.status_code == 200
    token = res.json()["access_token"]
    return {"Authorization": f"Bearer {token}"}


def test_rbac_candidate_cannot_post_job(client):
    cand = auth_headers(client, "c@example.com", "password123", "candidate")
    res = client.post(
        "/jobs/",
        headers=cand,
        json={
            "title": "Backend Engineer",
            "company_name": "Acme",
            "location": "Kochi",
            "job_type": "remote",
            "description": "Build modern Python and FastAPI microservices.",
        },
    )
    assert res.status_code == 403


def test_duplicate_application_blocked_and_status_workflow(client):
    rec = auth_headers(client, "r@example.com", "password123", "recruiter")
    cand = auth_headers(client, "c@example.com", "password123", "candidate")

    job = client.post(
        "/jobs/",
        headers=rec,
        json={
            "title": "Python Developer",
            "company_name": "Acme Tech",
            "location": "Kochi",
            "job_type": "full-time",
            "salary_min": 500000,
            "salary_max": 900000,
            "description": "Build REST APIs using FastAPI and PostgreSQL.",
        },
    ).json()

    # First apply succeeds
    a1 = client.post(
        f"/jobs/{job['id']}/apply",
        headers=cand,
        json={"resume_url": "https://example.com/resume.pdf"},
    )
    assert a1.status_code == 201
    app_id = a1.json()["id"]

    # Second apply blocked with 409
    a2 = client.post(
        f"/jobs/{job['id']}/apply",
        headers=cand,
        json={"resume_url": "https://example.com/resume.pdf"},
    )
    assert a2.status_code == 409

    # Valid transition applied -> shortlisted
    ok = client.patch(
        f"/applications/{app_id}/status",
        headers=rec,
        json={"status": "shortlisted"},
    )
    assert ok.status_code == 200

    # Invalid transition shortlisted -> applied
    bad = client.patch(
        f"/applications/{app_id}/status",
        headers=rec,
        json={"status": "applied"},
    )
    assert bad.status_code == 400
```

## 3. Run the Test Suite

```bash
pytest -v
```

## Production Security Checklist
* Passwords hashed with **Argon2** (`pwdlib`) — never plain text or MD5/SHA256.
* `SECRET_KEY` and `DATABASE_URL` loaded from `.env` (never committed to Git).
* Separate `access` and `refresh` JWT token types checked explicitly.
* **Allowlisted** `sort_by` and `order` values — zero dynamic SQL string interpolation.
* Ownership checks on **every** `PATCH`/`DELETE` (`job.recruiter_id == user.id`).
* Strict `ALLOWED_ORIGINS` list in `CORSMiddleware`.
* Database-level `UNIQUE`, `CHECK`, and `FOREIGN KEY` constraints backing API checks.
