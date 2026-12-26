---
layout: page
title: Build a CRUD API
permalink: /fastapi/in-memory-crud-api/
nav_order: 5
---

# Build a Complete In-Memory CRUD API

Before adding a database, let's build a clean **Tasks CRUD API** using a simple Python list in `main.py`. Try every endpoint in **http://127.0.0.1:8000/docs**!

```python
from fastapi import FastAPI, HTTPException, Response, status
from pydantic import BaseModel, Field

app = FastAPI(title="LPM Tasks API")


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


# Temporary in-memory storage (resets when server restarts)
tasks: list[dict] = [
    {"id": 1, "title": "Learn FastAPI routing", "done": True},
    {"id": 2, "title": "Connect PostgreSQL", "done": False},
]
next_id = 3


def find_task(task_id: int) -> dict | None:
    return next((t for t in tasks if t["id"] == task_id), None)


# CREATE
@app.post("/tasks", response_model=TaskOut, status_code=status.HTTP_201_CREATED)
def create_task(payload: TaskCreate):
    global next_id
    new_task = {"id": next_id, **payload.model_dump()}
    tasks.append(new_task)
    next_id += 1
    return new_task


# READ (all + optional filter)
@app.get("/tasks", response_model=list[TaskOut])
def list_tasks(done: bool | None = None):
    if done is None:
        return tasks
    return [t for t in tasks if t["done"] == done]


# READ (one)
@app.get("/tasks/{task_id}", response_model=TaskOut)
def get_task(task_id: int):
    task = find_task(task_id)
    if not task:
        raise HTTPException(status_code=404, detail="Task not found")
    return task


# UPDATE (partial)
@app.patch("/tasks/{task_id}", response_model=TaskOut)
def update_task(task_id: int, payload: TaskUpdate):
    task = find_task(task_id)
    if not task:
        raise HTTPException(status_code=404, detail="Task not found")
    updates = payload.model_dump(exclude_unset=True)
    task.update(updates)
    return task


# DELETE
@app.delete("/tasks/{task_id}", status_code=status.HTTP_204_NO_CONTENT)
def delete_task(task_id: int):
    task = find_task(task_id)
    if not task:
        raise HTTPException(status_code=404, detail="Task not found")
    tasks.remove(task)
    return Response(status_code=status.HTTP_204_NO_CONTENT)
```

### Notice the Key Detail in `PATCH`
`payload.model_dump(exclude_unset=True)` returns **only the fields the client actually sent** — so sending `{"done": true}` won't accidentally overwrite `title` with `None`.

---

## Run & Test

Save as `main.py` (with `.venv` activated) and start the server:

```bash
fastapi dev main.py
```

Open **http://127.0.0.1:8000/docs** or run these commands (`curl.exe` on Windows PowerShell):

```bash
# List tasks
curl http://127.0.0.1:8000/tasks

# Create a task (201)
curl -X POST http://127.0.0.1:8000/tasks \
  -H "Content-Type: application/json" \
  -d '{"title": "Test CRUD endpoints"}'

# Update task 3 (200)
curl -X PATCH http://127.0.0.1:8000/tasks/3 \
  -H "Content-Type: application/json" \
  -d '{"done": true}'

# Delete task 3 (204)
curl -i -X DELETE http://127.0.0.1:8000/tasks/3
```

### What's Missing Here?
This list disappears whenever the server restarts, and anyone can edit anyone else's tasks. Next, we'll learn proper error handling, dependencies, **PostgreSQL persistence** (raw SQL first, then ORM), and **JWT authentication**.
