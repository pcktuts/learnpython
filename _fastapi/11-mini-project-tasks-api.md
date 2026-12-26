---
layout: page
title: "Mini Project: Tasks API"
permalink: /fastapi/mini-project-tasks-api/
nav_order: 12
---

# Mini Project: Authenticated Tasks API (PostgreSQL)

Let's tie **everything** together: each registered user owns their own private tasks stored in **PostgreSQL**, protected by **JWT authentication**.

## 1. Link `Task` to `User` (`app/models.py`)

Add a foreign key `owner_id` so every task belongs to one user:

```python
from sqlalchemy import Boolean, ForeignKey, String
from sqlalchemy.orm import Mapped, mapped_column
from app.database import Base


class User(Base):
    __tablename__ = "users"

    id: Mapped[int] = mapped_column(primary_key=True)
    email: Mapped[str] = mapped_column(String(120), unique=True, nullable=False)
    hashed_password: Mapped[str] = mapped_column(String(255), nullable=False)


class Task(Base):
    __tablename__ = "tasks"

    id: Mapped[int] = mapped_column(primary_key=True)
    title: Mapped[str] = mapped_column(String(100), nullable=False)
    done: Mapped[bool] = mapped_column(Boolean, default=False, nullable=False)
    owner_id: Mapped[int] = mapped_column(ForeignKey("users.id"), nullable=False)
```

## 2. Enforce Ownership in Every Route (`app/routers/tasks.py`)

```python
from typing import Annotated
from fastapi import APIRouter, Depends, HTTPException, Response, status
from sqlalchemy import select
from sqlalchemy.orm import Session

from app import models, schemas
from app.database import get_db
from app.routers.auth import get_current_user

router = APIRouter(prefix="/tasks", tags=["Tasks"])

DB = Annotated[Session, Depends(get_db)]
CurrentUser = Annotated[models.User, Depends(get_current_user)]


@router.post("/", response_model=schemas.TaskOut, status_code=status.HTTP_201_CREATED)
def create_task(payload: schemas.TaskCreate, db: DB, user: CurrentUser):
    task = models.Task(**payload.model_dump(), owner_id=user.id)
    db.add(task)
    db.commit()
    db.refresh(task)
    return task


@router.get("/", response_model=list[schemas.TaskOut])
def list_tasks(db: DB, user: CurrentUser, done: bool | None = None):
    stmt = select(models.Task).where(models.Task.owner_id == user.id)
    if done is not None:
        stmt = stmt.where(models.Task.done == done)
    return db.scalars(stmt.order_by(models.Task.id)).all()


@router.delete("/{task_id}", status_code=status.HTTP_204_NO_CONTENT)
def delete_task(task_id: int, db: DB, user: CurrentUser):
    task = db.get(models.Task, task_id)
    if not task:
        raise HTTPException(status_code=404, detail="Task not found")
    if task.owner_id != user.id:
        raise HTTPException(status_code=403, detail="Not allowed to delete this task")
    db.delete(task)
    db.commit()
    return Response(status_code=status.HTTP_204_NO_CONTENT)
```

## 3. Start the App

Make sure PostgreSQL is running, `.env` is configured, and your `.venv` is activated. Run from the `tasks-api/` root folder:

```bash
fastapi dev app/main.py
```

Open **http://127.0.0.1:8000/docs** (and keep the server running while testing).

## 4. End-to-End Verification Checklist in `/docs`
1. `POST /auth/register` — Register **User A** (`anu@example.com`).
2. `POST /auth/login` — Click **Authorize** in `/docs` and sign in as User A.
3. `POST /tasks` — Create a task; verify `201 Created`.
4. `GET /tasks` — Confirm User A sees their task.
5. Register **User B** (`rahul@example.com`), authorize as User B, and try `DELETE /tasks/1` → confirm **`403 Forbidden`**.
6. Log out (clear Authorize) and call `GET /tasks` → confirm **`401 Unauthorized`**.

## Suggested Next-Step Extensions
* Add **Alembic** migrations (`pip install alembic`) instead of `create_all()`.
* Plug in [Pagination, Search & Filtering]({{ '/fastapi/pagination-search-filter/' | relative_url }}) (`page`, `page_size`, `search`, safe `sort_by`, and cursor pagination) on `GET /tasks`.
* Connect a simple **HTML/CSS/JS** frontend (using `fetch()`) via CORS.
* Containerize the API + PostgreSQL with **Docker Compose**.
