---
layout: page
title: Routing & Parameters
permalink: /fastapi/routing-and-parameters/
nav_order: 4
has_children: true
---

# Routing, Path & Query Parameters

FastAPI reads your **Python type hints** to automatically parse, convert, and validate incoming URL data.

---

## Path Parameters (Identify a Resource)

Values inside `{}` become function arguments:

```python
from fastapi import FastAPI

app = FastAPI()


@app.get("/tasks/{task_id}")
def get_task(task_id: int):
    return {"task_id": task_id}
```

* `GET /tasks/5` → `{"task_id": 5}` (automatically converted to `int`).
* `GET /tasks/abc` → **`422 Unprocessable Entity`** automatically, because `"abc"` is not an integer!

### Route Ordering Gotcha

Always place **fixed paths before dynamic paths**:

Bad practice
{: .label .label-red }
```python
@app.get("/users/{user_id}")  # Matches "/users/me" first and fails int validation!
def get_user(user_id: int): ...

@app.get("/users/me")
def get_me(): ...
```

Best practice
{: .label .label-green }
```python
@app.get("/users/me")
def get_me():
    return {"user": "current user"}

@app.get("/users/{user_id}")
def get_user(user_id: int):
    return {"user_id": user_id}
```

---

## Query Parameters (Filter, Search, Paginate)

Any function parameter **not** in the path becomes a query parameter (`?key=value`):

```python
from fastapi import FastAPI

app = FastAPI()


@app.get("/tasks")
def list_tasks(skip: int = 0, limit: int = 10, search: str | None = None):
    return {
        "skip": skip,
        "limit": limit,
        "search": search,
    }
```

| Request URL | Parsed Arguments |
|:------------|:-----------------|
| `/tasks` | `skip=0, limit=10, search=None` |
| `/tasks?skip=10&limit=5` | `skip=10, limit=5, search=None` |
| `/tasks?search=python` | `skip=0, limit=10, search="python"` |

### Combining Path + Query Parameters

```python
@app.get("/users/{user_id}/tasks")
def user_tasks(user_id: int, done: bool = False):
    return {"user_id": user_id, "done": done}
```

* `GET /users/3/tasks?done=true` → `{"user_id": 3, "done": true}`.

---

## Run & Test

Save the snippet in `main.py` (with `.venv` activated) and start the server:

```bash
fastapi dev main.py
```

Test in **http://127.0.0.1:8000/docs** or with `curl` (`curl.exe` on Windows PowerShell):

```bash
curl http://127.0.0.1:8000/tasks/5
curl http://127.0.0.1:8000/tasks/abc            # Expect 422 validation error
curl "http://127.0.0.1:8000/tasks?skip=10&limit=5&search=python"
```
