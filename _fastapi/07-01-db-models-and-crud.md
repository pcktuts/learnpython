---
layout: page
title: ORM CRUD (SQLAlchemy)
permalink: /fastapi/db-models-and-crud/
nav_order: 2
parent: Database (PostgreSQL)
---

# ORM CRUD with SQLAlchemy 2.0

Now that you have built CRUD with **raw SQL (`psycopg`)**, let's build the exact same Tasks API with **SQLAlchemy 2.0 ORM**. An **ORM** (Object-Relational Mapper) maps Python classes to database tables so you work with Python objects instead of writing repetitive SQL strings for everyday CRUD.

## Raw SQL vs ORM

| Task | Raw SQL (`psycopg`) | SQLAlchemy 2.0 ORM |
|:-----|:--------------------|:-------------------|
| Create row | `INSERT INTO tasks ... RETURNING *` | `db.add(task); db.commit(); db.refresh(task)` |
| Fetch by ID | `SELECT ... WHERE id = %s` | `db.get(models.Task, task_id)` |
| Update | Manual `UPDATE ... SET ...` | Modify attributes on object + `db.commit()` |
| Delete | `DELETE FROM tasks WHERE id = %s` | `db.delete(task); db.commit()` |
| Complex reporting queries | **Often clearer & faster** | Possible, but SQL strings can be simpler |

## 1. Install SQLAlchemy

```bash
pip install sqlalchemy
```

## 2. Create `database.py`

In SQLAlchemy, prefix your PostgreSQL URL with `postgresql+psycopg://` (or update `DATABASE_URL` in `.env`):

```python
from collections.abc import Generator
from sqlalchemy import create_engine
from sqlalchemy.orm import DeclarativeBase, Session, sessionmaker
from config import settings

sqlalchemy_url = settings.database_url.replace(
    "postgresql://", "postgresql+psycopg://", 1
)

engine = create_engine(sqlalchemy_url)
SessionLocal = sessionmaker(bind=engine, autoflush=False, autocommit=False)


class Base(DeclarativeBase):
    pass


def get_db() -> Generator[Session, None, None]:
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()
```

## 3. Define the Table Model (`models.py`)

```python
from sqlalchemy import Boolean, String
from sqlalchemy.orm import Mapped, mapped_column
from database import Base


class Task(Base):
    __tablename__ = "tasks"

    id: Mapped[int] = mapped_column(primary_key=True)
    title: Mapped[str] = mapped_column(String(100), nullable=False)
    done: Mapped[bool] = mapped_column(Boolean, default=False, nullable=False)
```

## 4. Update Pydantic Schemas (`schemas.py`)

Add `ConfigDict(from_attributes=True)` so Pydantic can read directly from SQLAlchemy objects:

```python
from pydantic import BaseModel, ConfigDict, Field


class TaskCreate(BaseModel):
    title: str = Field(min_length=2, max_length=100)
    done: bool = False


class TaskUpdate(BaseModel):
    title: str | None = Field(default=None, min_length=2, max_length=100)
    done: bool | None = None


class TaskOut(BaseModel):
    model_config = ConfigDict(from_attributes=True)

    id: int
    title: str
    done: bool
```

## 5. Wire CRUD Routes to PostgreSQL (`main.py`)

```python
from typing import Annotated
from fastapi import Depends, FastAPI, HTTPException, Response, status
from sqlalchemy import select
from sqlalchemy.orm import Session

import models
import schemas
from database import Base, engine, get_db

Base.metadata.create_all(bind=engine)

app = FastAPI(title="LPM Tasks API (SQLAlchemy ORM)")

DB = Annotated[Session, Depends(get_db)]


@app.post("/tasks", response_model=schemas.TaskOut, status_code=status.HTTP_201_CREATED)
def create_task(payload: schemas.TaskCreate, db: DB):
    task = models.Task(**payload.model_dump())
    db.add(task)
    db.commit()
    db.refresh(task)  # Loads the auto-generated id from PostgreSQL
    return task


@app.get("/tasks", response_model=list[schemas.TaskOut])
def list_tasks(db: DB, done: bool | None = None):
    stmt = select(models.Task).order_by(models.Task.id)
    if done is not None:
        stmt = stmt.where(models.Task.done == done)
    return db.scalars(stmt).all()


@app.get("/tasks/{task_id}", response_model=schemas.TaskOut)
def get_task(task_id: int, db: DB):
    task = db.get(models.Task, task_id)
    if not task:
        raise HTTPException(status_code=404, detail="Task not found")
    return task


@app.patch("/tasks/{task_id}", response_model=schemas.TaskOut)
def update_task(task_id: int, payload: schemas.TaskUpdate, db: DB):
    task = db.get(models.Task, task_id)
    if not task:
        raise HTTPException(status_code=404, detail="Task not found")
    for key, value in payload.model_dump(exclude_unset=True).items():
        setattr(task, key, value)
    db.commit()
    db.refresh(task)
    return task


@app.delete("/tasks/{task_id}", status_code=status.HTTP_204_NO_CONTENT)
def delete_task(task_id: int, db: DB):
    task = db.get(models.Task, task_id)
    if not task:
        raise HTTPException(status_code=404, detail="Task not found")
    db.delete(task)
    db.commit()
    return Response(status_code=status.HTTP_204_NO_CONTENT)
```

## 6. Run & Test

```bash
fastapi dev main.py
```

Open **http://127.0.0.1:8000/docs** (or use `curl.exe` on Windows / `curl` on Linux/macOS):

```bash
curl -X POST http://127.0.0.1:8000/tasks \
  -H "Content-Type: application/json" \
  -d '{"title": "Try SQLAlchemy ORM"}'

curl http://127.0.0.1:8000/tasks
```

Notice the tasks you created earlier with **raw SQL** appear right alongside the new ones — it is the exact same PostgreSQL `tasks` table!

Note
{: .label .label-blue }
`Base.metadata.create_all(bind=engine)` is great for learning and quick prototypes. For production apps where tables evolve over time, use **Alembic** migrations.
