---
layout: page
title: API Versioning
permalink: /advanced-backend/api-versioning/
nav_order: 8
---

# Demo 7: API Versioning (Without Breaking Old Clients)

![API Versioning architecture diagram showing v1 deprecated and v2 current sharing one service layer with LPM watermark]({{ '/assets/images/adv-api-versioning.svg' | relative_url }})

Note
{: .label .label-blue }
**Your PostgreSQL database schema stays single (one source of truth).** Only the **API request/response schemas** (Pydantic DTOs like `UserV1`, `UserV2`) are versioned so older clients keep working!

**Real-world scenario:** Thousands of users still have your 2025 Android app installed expecting `{"name": "Anu Menon"}`. Your new 2026 web app needs `{"first_name": "Anu", "last_name": "Menon"}`. Changing `/users/1` in place **immediately crashes** old mobile apps!

## Versioning Strategies Compared

| Strategy | Example | Pros | Cons |
|:---------|:--------|:-----|:-----|
| **URL Path** *(Most popular!)* | `/api/v1/users` vs `/api/v2/users` | Clear, easy to cache & inspect in logs | URL changes on major version |
| **Header** | `Accept: application/vnd.app.v2+json` | Clean URLs | Harder to test in browser |
| **Query Param** | `/api/users?version=2` | Easy to try quickly | Easy to forget; awkward caching |

---

## ❌ Bad Code: Breaking Change Directly in Place

```python
# BAD: renamed "name" -> "first_name" + "last_name" on the SAME URL!
# Every older mobile app reading data["name"] crashes with KeyError/undefined.
@app.get("/users/{user_id}")
def get_user(user_id: int):
    return {"id": user_id, "first_name": "Anu", "last_name": "Menon"}
```

---

## ✅ Fixed Better Code: Standalone Demo (`demo-07-api-versioning/`)

Uses **separate `APIRouter`s (`v1` & `v2`)**, **one shared service layer** (zero duplicated business logic!), and standard **`Deprecation` / `Sunset` headers** on `v1`!

```powershell
mkdir demo-07-api-versioning
cd demo-07-api-versioning
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install "fastapi[standard]"
```

`main.py`:

```python
from fastapi import APIRouter, FastAPI, HTTPException, Response
from pydantic import BaseModel

# 1. Shared domain data / service (SINGLE source of truth!)
USERS_DB = {
    1: {"id": 1, "first_name": "Anu", "last_name": "Menon", "email": "anu@example.com", "roles": ["candidate"]},
    2: {"id": 2, "first_name": "Rahul", "last_name": "Nair", "email": "rahul@example.com", "roles": ["recruiter"]},
}


def get_user_record(user_id: int) -> dict:
    user = USERS_DB.get(user_id)
    if not user:
        raise HTTPException(status_code=404, detail="User not found")
    return user


# 2. Versioned schemas
class UserV1(BaseModel):
    id: int
    name: str
    email: str


class UserV2(BaseModel):
    id: int
    first_name: str
    last_name: str
    email: str
    roles: list[str]


# 3. v1 Router (deprecated, stays backwards-compatible!)
v1 = APIRouter(prefix="/api/v1", tags=["v1 (Deprecated)"])


@v1.get("/users/{user_id}", response_model=UserV1, deprecated=True)
def get_user_v1(user_id: int, response: Response):
    u = get_user_record(user_id)
    response.headers["Deprecation"] = "true"
    response.headers["Sunset"] = "Wed, 30 Jun 2027 00:00:00 GMT"
    response.headers["Link"] = '</api/v2/users/{}>; rel="successor-version"'.format(user_id)
    return {"id": u["id"], "name": f"{u['first_name']} {u['last_name']}", "email": u["email"]}


# 4. v2 Router (current)
v2 = APIRouter(prefix="/api/v2", tags=["v2 (Current)"])


@v2.get("/users/{user_id}", response_model=UserV2)
def get_user_v2(user_id: int):
    return get_user_record(user_id)


app = FastAPI(title="Demo 7 - API Versioning")
app.include_router(v1)
app.include_router(v2)
```

## Run & Test

```bash
fastapi dev main.py
```

```bash
# Old mobile app keeps working (with Deprecation & Sunset headers!)
curl -i http://127.0.0.1:8000/api/v1/users/1

# New web/mobile app gets v2 structure
curl -i http://127.0.0.1:8000/api/v2/users/1
```

Open **http://127.0.0.1:8000/docs** — notice `v1` is automatically marked **strikethrough / deprecated** in Swagger UI!
