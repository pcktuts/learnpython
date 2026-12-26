---
layout: page
title: Request Body & Pydantic
permalink: /fastapi/request-body-and-pydantic/
nav_order: 1
parent: Routing & Parameters
---

# Request Body & Pydantic Schemas

For `POST`, `PUT`, and `PATCH` requests, clients send data in the **JSON request body**. FastAPI uses **Pydantic** (`BaseModel`) to validate both **incoming requests** and **outgoing responses**.

## Minimal Request Body Example

```python
from fastapi import FastAPI
from pydantic import BaseModel, Field

app = FastAPI()


class TaskCreate(BaseModel):
    title: str = Field(min_length=2, max_length=100)
    description: str | None = None
    done: bool = False


@app.post("/tasks")
def create_task(task: TaskCreate):
    return {"received": task.model_dump()}
```

Send this JSON in `/docs`:

```json
{
  "title": "Practice FastAPI"
}
```

Output
{: .label .label-green }
```json
{
  "received": {
    "title": "Practice FastAPI",
    "description": null,
    "done": false
  }
}
```

If someone sends `{"title": "a"}` (too short) or forgets `title`, FastAPI **automatically rejects it with `422`** and a clear error message.

---

## Separate Input & Output Schemas (Critical Pattern!)

**Never** return the exact same schema you accept from users — for example, you accept `password` on signup, but you must **never** return `password` in the response!

```python
from pydantic import BaseModel, EmailStr, Field


class UserCreate(BaseModel):
    full_name: str = Field(min_length=2)
    email: EmailStr
    password: str = Field(min_length=8)


class UserOut(BaseModel):
    id: int
    full_name: str
    email: EmailStr
    # Notice: NO password field here!


@app.post("/users", response_model=UserOut, status_code=201)
def create_user(user: UserCreate):
    saved_user = {
        "id": 1,
        "full_name": user.full_name,
        "email": user.email,
        "password": "hashed_secret_never_sent_back",
    }
    return saved_user  # FastAPI automatically strips "password"!
```

Note
{: .label .label-blue }
Using `EmailStr` requires `email-validator`, which is already included when you install `"fastapi[standard]"`.

## Common Schema Naming Convention

| Schema | Purpose |
|:-------|:--------|
| `TaskCreate` | Fields required when creating (`POST`) |
| `TaskUpdate` | Optional fields for updating (`PATCH`) |
| `TaskOut` | Safe fields returned to clients (`response_model`) |

---

## Run & Test

Save in `main.py` (with `.venv` activated) and start the server:

```bash
fastapi dev main.py
```

Test valid and invalid payloads in **http://127.0.0.1:8000/docs** or with `curl`:

```bash
# Valid request (200)
curl -X POST http://127.0.0.1:8000/tasks \
  -H "Content-Type: application/json" \
  -d '{"title": "Practice FastAPI"}'

# Invalid request (422 - title too short)
curl -i -X POST http://127.0.0.1:8000/tasks \
  -H "Content-Type: application/json" \
  -d '{"title": "a"}'
```
