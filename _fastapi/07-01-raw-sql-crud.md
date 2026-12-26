---
layout: page
title: Raw SQL CRUD (psycopg)
permalink: /fastapi/raw-sql-crud/
nav_order: 1
parent: Database (PostgreSQL)
---

# Raw SQL CRUD API with `psycopg`

Let's replace our in-memory list with **real PostgreSQL SQL queries** before introducing any ORM.

> **Security rule (from [SQL Injection]({{ '/postgresql/sql-injection/' | relative_url }})):** Always pass user values via **`%s` placeholders** (`conn.execute(sql, (value,))`). **Never** use Python f-strings to build SQL queries!

## Complete `main.py` (Raw SQL Tasks API)

Make sure `config.py`, `.env`, `db.py`, and the `tasks` table from the previous page are already created.

```python
from typing import Annotated
import psycopg
from fastapi import Depends, FastAPI, HTTPException, Response, status
from pydantic import BaseModel, Field

from db import get_conn

app = FastAPI(title="LPM Tasks API (Raw SQL)")

Conn = Annotated[psycopg.Connection, Depends(get_conn)]


class TaskCreate(BaseModel):
    title: str = Field(min_length=2, max_length=100)
    done: bool = False


class TaskUpdate(BaseModel):
    title: str | None = Field(default=None, min_length=2, max_length=100)
    done: bool | None = None


class TaskOut(BaseModel):
    id: int
    title: str
    done: bool


# CREATE
@app.post("/tasks", response_model=TaskOut, status_code=status.HTTP_201_CREATED)
def create_task(payload: TaskCreate, conn: Conn):
    row = conn.execute(
        "INSERT INTO tasks (title, done) VALUES (%s, %s) RETURNING id, title, done",
        (payload.title, payload.done),
    ).fetchone()
    return row


# READ (all + optional filter)
@app.get("/tasks", response_model=list[TaskOut])
def list_tasks(conn: Conn, done: bool | None = None):
    if done is None:
        return conn.execute(
            "SELECT id, title, done FROM tasks ORDER BY id"
        ).fetchall()
    return conn.execute(
        "SELECT id, title, done FROM tasks WHERE done = %s ORDER BY id",
        (done,),
    ).fetchall()


# READ (one)
@app.get("/tasks/{task_id}", response_model=TaskOut)
def get_task(task_id: int, conn: Conn):
    row = conn.execute(
        "SELECT id, title, done FROM tasks WHERE id = %s",
        (task_id,),
    ).fetchone()
    if not row:
        raise HTTPException(status_code=404, detail="Task not found")
    return row


# UPDATE (partial)
@app.patch("/tasks/{task_id}", response_model=TaskOut)
def update_task(task_id: int, payload: TaskUpdate, conn: Conn):
    existing = conn.execute(
        "SELECT id, title, done FROM tasks WHERE id = %s",
        (task_id,),
    ).fetchone()
    if not existing:
        raise HTTPException(status_code=404, detail="Task not found")

    new_title = payload.title if payload.title is not None else existing["title"]
    new_done = payload.done if payload.done is not None else existing["done"]

    return conn.execute(
        "UPDATE tasks SET title = %s, done = %s WHERE id = %s RETURNING id, title, done",
        (new_title, new_done, task_id),
    ).fetchone()


# DELETE
@app.delete("/tasks/{task_id}", status_code=status.HTTP_204_NO_CONTENT)
def delete_task(task_id: int, conn: Conn):
    deleted = conn.execute(
        "DELETE FROM tasks WHERE id = %s RETURNING id",
        (task_id,),
    ).fetchone()
    if not deleted:
        raise HTTPException(status_code=404, detail="Task not found")
    return Response(status_code=status.HTTP_204_NO_CONTENT)
```

---

## Run & Test

Start the server:

```bash
fastapi dev main.py
```

Test every CRUD endpoint in **http://127.0.0.1:8000/docs**, or via `curl`:

```bash
# 1. Create a task
curl -X POST http://127.0.0.1:8000/tasks \
  -H "Content-Type: application/json" \
  -d '{"title": "Practice raw SQL"}'

# 2. List all tasks
curl http://127.0.0.1:8000/tasks

# 3. Update task 1
curl -X PATCH http://127.0.0.1:8000/tasks/1 \
  -H "Content-Type: application/json" \
  -d '{"done": true}'

# 4. Delete task 1
curl -i -X DELETE http://127.0.0.1:8000/tasks/1
```

*(On Windows PowerShell, use **Swagger UI** at `/docs` or `curl.exe` instead of the `curl` alias.)*

Restart `fastapi dev main.py` and call `GET /tasks` — your rows stay safely saved in PostgreSQL! Check directly in `psql` with `SELECT * FROM tasks;`.

Next, see how **SQLAlchemy 2.0 ORM** replaces repetitive SQL strings with Python classes in [ORM CRUD (SQLAlchemy)]({{ '/fastapi/db-models-and-crud/' | relative_url }}).
