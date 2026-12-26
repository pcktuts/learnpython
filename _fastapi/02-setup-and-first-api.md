---
layout: page
title: Setup & First API
permalink: /fastapi/setup-and-first-api/
nav_order: 3
---

# Setup & Your First FastAPI App

Always create a **virtual environment (`venv`)** per project so dependencies never clash across projects.

## 1. Create Project Folder & Virtual Environment

**Windows (PowerShell):**
```powershell
mkdir fastapi-demo
cd fastapi-demo
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

**Ubuntu / macOS:**
```bash
mkdir fastapi-demo
cd fastapi-demo
python3 -m venv .venv
source .venv/bin/activate
```

> You should see `(.venv)` at the start of your terminal prompt.

## 2. Install FastAPI

```bash
pip install "fastapi[standard]"
```

This installs FastAPI along with `uvicorn` (the server), `pydantic` (validation), and the `fastapi` CLI command.

---

## 3. Write Your First `main.py`

```python
from fastapi import FastAPI

app = FastAPI()


@app.get("/")
def read_root():
    return {"message": "Hello, FastAPI!"}


@app.get("/health")
def health_check():
    return {"status": "ok"}
```

## 4. Run the Development Server

```bash
fastapi dev main.py
```

The server starts at **http://127.0.0.1:8000** and **auto-reloads** whenever you save a file.

## 5. Test Your API in the Browser

| URL | What You See |
|:----|:-------------|
| http://127.0.0.1:8000/ | `{"message": "Hello, FastAPI!"}` |
| http://127.0.0.1:8000/health | `{"status": "ok"}` |
| http://127.0.0.1:8000/docs | **Swagger UI** — interactive API playground |
| http://127.0.0.1:8000/redoc | Clean read-only API documentation |

You can also test from a terminal with `curl`:

```bash
curl http://127.0.0.1:8000/
```

Output
{: .label .label-green }
```json
{"message":"Hello, FastAPI!"}
```

Tip
{: .label .label-green }
Add `.venv/` and `.env` to your `.gitignore` immediately so you never push virtual environments or secrets to GitHub.
