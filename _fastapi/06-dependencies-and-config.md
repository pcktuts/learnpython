---
layout: page
title: Dependencies & Config
permalink: /fastapi/dependencies-and-config/
nav_order: 7
---

# Dependency Injection (`Depends`) & Config

As your API grows, multiple routes need the **same shared logic** — pagination parameters, a database session, or the currently logged-in user. FastAPI handles this cleanly with **`Depends`**.

## 1. Simple `Depends` Example (Shared Pagination)

Instead of repeating `skip` and `limit` on every endpoint:

```python
from typing import Annotated
from fastapi import Depends, FastAPI, Query

app = FastAPI()


def pagination_params(
    skip: int = Query(default=0, ge=0),
    limit: int = Query(default=10, ge=1, le=100),
):
    return {"skip": skip, "limit": limit}


Pagination = Annotated[dict, Depends(pagination_params)]


@app.get("/tasks")
def list_tasks(page: Pagination):
    return {"tasks": [], "pagination": page}


@app.get("/users")
def list_users(page: Pagination):
    return {"users": [], "pagination": page}
```

FastAPI automatically validates `skip >= 0` and `1 <= limit <= 100`, runs `pagination_params`, and documents both parameters in `/docs`.

---

## 2. Environment Variables & Secrets (`.env`)

**Never hardcode** database passwords or JWT secret keys in Python files. Store them in a `.env` file (and keep `.env` in `.gitignore`!).

Install `pydantic-settings`:

```bash
pip install pydantic-settings
```

Create `.env`:

```text
DATABASE_URL=postgresql+psycopg://postgres:yourpassword@localhost:5432/tasks_db
SECRET_KEY=replace-this-with-a-long-random-secret
```

Create `config.py`:

```python
from pydantic_settings import BaseSettings, SettingsConfigDict


class Settings(BaseSettings):
    database_url: str
    secret_key: str
    algorithm: str = "HS256"
    access_token_expire_minutes: int = 30

    model_config = SettingsConfigDict(env_file=".env")


settings = Settings()
```

Use it anywhere:

```python
from config import settings

print(settings.access_token_expire_minutes)
```

Tip
{: .label .label-green }
Commit a safe `.env.example` file with dummy values so teammates know which environment variables are required, while keeping the real `.env` out of Git.

---

## Run & Test

1. Start the pagination example (`main.py`):
   ```bash
   fastapi dev main.py
   ```
2. Test valid and out-of-range query values in **http://127.0.0.1:8000/docs** or via `curl`:
   ```bash
   curl "http://127.0.0.1:8000/tasks?skip=0&limit=5"
   curl -i "http://127.0.0.1:8000/tasks?limit=500"   # Expect 422 (le=100)
   ```
3. Verify your `.env` loads cleanly:
   ```bash
   python -c "from config import settings; print(settings.access_token_expire_minutes)"
   ```
