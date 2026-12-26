---
layout: page
title: Project Structure & CORS
permalink: /fastapi/project-structure-and-cors/
nav_order: 10
---

# Clean Project Structure (`APIRouter`) & CORS

A single `main.py` works great while learning, but real APIs stay readable when split into clean modules.

## Recommended Beginner Folder Layout

```text
tasks-api/
├── app/
│   ├── __init__.py
│   ├── main.py          # Creates FastAPI app, CORS, mounts routers
│   ├── config.py        # Settings loaded from .env
│   ├── database.py      # SQLAlchemy engine, SessionLocal, get_db
│   ├── models.py        # SQLAlchemy tables (User, Task)
│   ├── schemas.py       # Pydantic request/response models
│   ├── security.py      # Password hashing & JWT helpers
│   └── routers/
│       ├── __init__.py
│       ├── auth.py      # /auth/register, /auth/login, /auth/me
│       └── tasks.py     # /tasks CRUD routes
├── tests/
│   └── test_tasks.py
├── .env
├── .env.example
├── .gitignore
└── requirements.txt
```

## Using `APIRouter` (`app/routers/tasks.py`)

```python
from fastapi import APIRouter

router = APIRouter(prefix="/tasks", tags=["Tasks"])


@router.get("/")
def list_tasks():
    return []
```

Mount routers inside `app/main.py`:

```python
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware
from app.routers import auth, tasks

app = FastAPI(title="LPM Tasks API")

# Allow your frontend origin (e.g. Live Server or React/Vite) to call this API
app.add_middleware(
    CORSMiddleware,
    allow_origins=[
        "http://127.0.0.1:5500",
        "http://localhost:5173",
    ],
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)

app.include_router(auth.router)
app.include_router(tasks.router)
```

Run it from the `tasks-api/` root folder (with `.venv` activated):

```bash
fastapi dev app/main.py
```

Test the mounted router at **http://127.0.0.1:8000/docs** or:

```bash
curl http://127.0.0.1:8000/tasks/
```

---

## Why Do We Need CORS?

Browsers block JavaScript on `http://localhost:5500` or `http://localhost:5173` (your frontend) from calling `http://localhost:8000` (your FastAPI backend) unless the backend explicitly allows that origin via **CORS** headers.

Verify CORS in your browser console from an allowed frontend page:

```js
fetch("http://127.0.0.1:8000/tasks/")
  .then((res) => res.json())
  .then(console.log);
```

Warning
{: .label .label-red }
Never use `allow_origins=["*"]` together with `allow_credentials=True` in production. Always list your exact frontend URLs!
