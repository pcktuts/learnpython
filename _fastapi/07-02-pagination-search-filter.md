---
layout: page
title: Pagination, Search & Filtering
permalink: /fastapi/pagination-search-filter/
nav_order: 3
parent: Database (PostgreSQL)
---

# Pagination, Search, Filtering & Sorting (Pro Pattern)

Never return all 100,000 rows from `GET /tasks`! Real production APIs combine **4 features** on list endpoints:

1. **Filtering** — exact match (`?done=false`)
2. **Search** — case-insensitive partial match (`?search=sql`)
3. **Sorting** — safe allowlisted column + direction (`?sort_by=title&order=asc`)
4. **Pagination** — bounded pages + metadata (`?page=1&page_size=10`)

---

## 1. Standard Paginated Response Envelope

Return a consistent wrapper so any frontend (React, mobile, plain JS) knows how many pages exist:

```python
import math
from typing import Literal
from pydantic import BaseModel, ConfigDict


class TaskOut(BaseModel):
    model_config = ConfigDict(from_attributes=True)
    id: int
    title: str
    done: bool


class Page[T](BaseModel):  # Python 3.12+ generic model
    items: list[T]
    total: int
    page: int
    page_size: int
    total_pages: int
    has_next: bool
    has_prev: bool


def build_page(items: list, total: int, page: int, page_size: int) -> dict:
    total_pages = math.ceil(total / page_size) if total > 0 else 1
    return {
        "items": items,
        "total": total,
        "page": page,
        "page_size": page_size,
        "total_pages": total_pages,
        "has_next": page < total_pages,
        "has_prev": page > 1,
    }
```

Example response for `GET /tasks?page=1&page_size=2`:

```json
{
  "items": [
    {"id": 1, "title": "Learn FastAPI", "done": true},
    {"id": 2, "title": "Practice raw SQL", "done": false}
  ],
  "total": 5,
  "page": 1,
  "page_size": 2,
  "total_pages": 3,
  "has_next": true,
  "has_prev": false
}
```

---

## 2. Raw SQL Implementation (`psycopg`)

> **Critical Security Rule:** `%s` placeholders work for **values**, **NOT** column names or `ASC`/`DESC`. Always validate `sort_by` and `order` against an **allowlist** (`Literal` + dictionary) so users can never inject SQL into `ORDER BY`!

```python
from typing import Annotated, Literal
import psycopg
from fastapi import Depends, FastAPI, Query

from db import get_conn

app = FastAPI(title="LPM Tasks API (Pro List Endpoint)")

Conn = Annotated[psycopg.Connection, Depends(get_conn)]

SORT_COLUMNS = {
    "id": "id",
    "title": "title",
    "done": "done",
}


@app.get("/tasks", response_model=Page[TaskOut])
def list_tasks(
    conn: Conn,
    page: int = Query(default=1, ge=1),
    page_size: int = Query(default=10, ge=1, le=100),
    done: bool | None = None,
    search: str | None = Query(default=None, min_length=1, max_length=100),
    sort_by: Literal["id", "title", "done"] = "id",
    order: Literal["asc", "desc"] = "asc",
):
    conditions: list[str] = []
    params: list = []

    if done is not None:
        conditions.append("done = %s")
        params.append(done)

    if search:
        conditions.append("title ILIKE %s")
        params.append(f"%{search.strip()}%")

    where_sql = f"WHERE {' AND '.join(conditions)}" if conditions else ""
    sort_col = SORT_COLUMNS[sort_by]
    sort_dir = "ASC" if order == "asc" else "DESC"
    offset = (page - 1) * page_size

    # 1. Total count matching filters (for total_pages)
    total = conn.execute(
        f"SELECT COUNT(*) AS cnt FROM tasks {where_sql}",
        params,
    ).fetchone()["cnt"]

    # 2. Fetch just the requested page
    items = conn.execute(
        f"""
        SELECT id, title, done
        FROM tasks
        {where_sql}
        ORDER BY {sort_col} {sort_dir}, id ASC
        LIMIT %s OFFSET %s
        """,
        [*params, page_size, offset],
    ).fetchall()

    return build_page(items, total, page, page_size)
```

Notice the secondary tie-breaker `, id ASC` in `ORDER BY` — without it, rows with equal values (like `done = false`) can shuffle randomly between pages!

---

## 3. SQLAlchemy 2.0 ORM Implementation

```python
from typing import Annotated, Literal
from fastapi import Depends, Query
from sqlalchemy import asc, desc, func, select
from sqlalchemy.orm import Session

import models
from database import get_db

ORM_SORT_COLUMNS = {
    "id": models.Task.id,
    "title": models.Task.title,
    "done": models.Task.done,
}


@app.get("/orm/tasks", response_model=Page[TaskOut])
def list_tasks_orm(
    db: Annotated[Session, Depends(get_db)],
    page: int = Query(default=1, ge=1),
    page_size: int = Query(default=10, ge=1, le=100),
    done: bool | None = None,
    search: str | None = Query(default=None, min_length=1, max_length=100),
    sort_by: Literal["id", "title", "done"] = "id",
    order: Literal["asc", "desc"] = "asc",
):
    stmt = select(models.Task)
    count_stmt = select(func.count(models.Task.id))

    if done is not None:
        stmt = stmt.where(models.Task.done == done)
        count_stmt = count_stmt.where(models.Task.done == done)

    if search:
        pattern = f"%{search.strip()}%"
        stmt = stmt.where(models.Task.title.ilike(pattern))
        count_stmt = count_stmt.where(models.Task.title.ilike(pattern))

    sort_col = ORM_SORT_COLUMNS[sort_by]
    order_expr = asc(sort_col) if order == "asc" else desc(sort_col)
    offset = (page - 1) * page_size

    total = db.scalar(count_stmt) or 0
    items = db.scalars(
        stmt.order_by(order_expr, models.Task.id.asc()).offset(offset).limit(page_size)
    ).all()

    return build_page(items, total, page, page_size)
```

---

## 4. Pro Level: Offset vs Cursor (Keyset) Pagination

`LIMIT 10 OFFSET 100000` forces PostgreSQL to scan and throw away 100,000 rows first — **slow** on huge feeds (social media, logs, orders). Use **cursor pagination** for infinite scroll or massive tables:

```python
@app.get("/tasks/feed")
def list_tasks_cursor(
    conn: Conn,
    cursor: int = Query(default=0, ge=0),
    limit: int = Query(default=10, ge=1, le=100),
):
    # Fetch one extra row to check if another page exists
    rows = conn.execute(
        """
        SELECT id, title, done
        FROM tasks
        WHERE id > %s
        ORDER BY id ASC
        LIMIT %s
        """,
        (cursor, limit + 1),
    ).fetchall()

    has_next = len(rows) > limit
    items = rows[:limit]
    next_cursor = items[-1]["id"] if has_next and items else None

    return {"items": items, "next_cursor": next_cursor, "has_next": has_next}
```

| Strategy | Best For | Trade-off |
|:---------|:---------|:----------|
| **Offset (`page`/`page_size`)** | Admin tables, jumping to page 5, showing `total_pages` | Slower at very deep pages (`OFFSET 100000`) |
| **Cursor (`cursor`/`limit`)** | Infinite scroll, mobile feeds, millions of rows | Fast & consistent; cannot jump straight to page 5 |

---

## 5. Run & Test

Start the server (with PostgreSQL running and a few tasks inserted):

```bash
fastapi dev main.py
```

Test every combination in **http://127.0.0.1:8000/docs** or with `curl` (`curl.exe` on Windows PowerShell):

```bash
# Page 1, 2 items per page
curl "http://127.0.0.1:8000/tasks?page=1&page_size=2"

# Search case-insensitively + filter undone
curl "http://127.0.0.1:8000/tasks?search=sql&done=false"

# Sort descending by title
curl "http://127.0.0.1:8000/tasks?sort_by=title&order=desc"

# Verify SQL injection attempt is blocked automatically (422)
curl -i "http://127.0.0.1:8000/tasks?sort_by=id;DROP%20TABLE%20tasks"

# Cursor pagination
curl "http://127.0.0.1:8000/tasks/feed?cursor=0&limit=2"
```

Tip
{: .label .label-green }
Remember to add **indexes** (from [PostgreSQL Indexes]({{ '/postgresql/indexes/' | relative_url }})) on columns you frequently filter or sort by (`owner_id`, `done`, `created_at`) — your API stays fast even at millions of rows!
