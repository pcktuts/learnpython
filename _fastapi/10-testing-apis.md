---
layout: page
title: Testing with pytest
permalink: /fastapi/testing-apis/
nav_order: 11
---

# Testing APIs with `pytest` & `TestClient`

Automated tests let you verify every route in milliseconds — no more manually clicking 10 endpoints in `/docs` after every edit!

## 1. Install `pytest` & `httpx`

```bash
pip install pytest httpx
```

## 2. Write Your First Test (`tests/test_tasks.py`)

Assuming our in-memory `main.py` from earlier:

```python
from fastapi.testclient import TestClient
from main import app

client = TestClient(app)


def test_create_and_read_task():
    create_res = client.post("/tasks", json={"title": "Write tests"})
    assert create_res.status_code == 201
    created = create_res.json()
    assert created["title"] == "Write tests"
    assert created["done"] is False

    get_res = client.get(f"/tasks/{created['id']}")
    assert get_res.status_code == 200
    assert get_res.json()["id"] == created["id"]


def test_get_missing_task_returns_404():
    res = client.get("/tasks/99999")
    assert res.status_code == 404
    assert res.json()["detail"] == "Task not found"


def test_invalid_task_returns_422():
    res = client.post("/tasks", json={"title": "x"})  # Too short
    assert res.status_code == 422
```

## 3. Run Tests

You do **not** need `fastapi dev` running in another terminal — `TestClient` calls your FastAPI app directly in memory!

```bash
# Make sure .venv is activated and run from the project root
pytest -v
```

Output
{: .label .label-green }
```text
tests/test_tasks.py::test_create_and_read_task PASSED
tests/test_tasks.py::test_get_missing_task_returns_404 PASSED
tests/test_tasks.py::test_invalid_task_returns_422 PASSED
```

## 4. Overriding Dependencies in Tests

When testing routes that use `Depends(get_db)` or `Depends(get_current_user)`, swap in a test database or fake user without touching your real routes:

```python
app.dependency_overrides[get_db] = override_get_test_db
# ... run test requests ...
app.dependency_overrides.clear()
```

Best practice
{: .label .label-green }
For every endpoint, test at least: **1 happy path** (`200`/`201`), **1 validation failure** (`422`), **1 missing record** (`404`), and **1 unauthorized access** (`401`/`403`) if protected.
