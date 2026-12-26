---
layout: page
title: Database (PostgreSQL)
permalink: /fastapi/database-with-postgresql/
nav_order: 8
has_children: true
---

# Connecting PostgreSQL (Raw SQL First → Then ORM)

Before using an ORM, we will first talk to **PostgreSQL** using **raw SQL (`psycopg`)** so you understand exactly what queries run against the database. Right after that, we will switch the same Tasks API to **SQLAlchemy 2.0 ORM** so you can clearly see what the ORM simplifies.

## 1. Install Packages

```bash
pip install "psycopg[binary]" pydantic-settings
```

*(We will install `sqlalchemy` in the ORM lesson next.)*

## 2. Create the Database & `tasks` Table

In `psql` or **pgAdmin 4**, create `tasks_db`:

```sql
CREATE DATABASE tasks_db;
```

Connect to `tasks_db` (`\c tasks_db` in `psql`, or open Query Tool on `tasks_db` in pgAdmin) and create the table:

```sql
CREATE TABLE tasks (
    id SERIAL PRIMARY KEY,
    title VARCHAR(100) NOT NULL,
    done BOOLEAN NOT NULL DEFAULT FALSE
);
```

## 3. Configure `.env` and `config.py`

In `.env` (keep this out of Git!):

```text
DATABASE_URL=postgresql://postgres:yourpassword@localhost:5432/tasks_db
SECRET_KEY=replace-this-with-a-long-random-secret
```

*(Make sure `config.py` from [Dependencies & Config]({{ '/fastapi/dependencies-and-config/' | relative_url }}) is in the same folder.)*

## 4. Create `db.py` (Raw Connection Dependency)

```python
from collections.abc import Generator
import psycopg
from psycopg.rows import dict_row
from config import settings


def get_conn() -> Generator[psycopg.Connection, None, None]:
    with psycopg.connect(settings.database_url, row_factory=dict_row) as conn:
        yield conn
```

* **`row_factory=dict_row`** returns every row as a Python dictionary (`{"id": 1, "title": "...", "done": False}`), matching FastAPI's JSON responses directly.
* The **`with`** block automatically commits on success, rolls back on error, and closes the connection cleanly when the request finishes.

## 5. Run & Verify Database Connection

Make sure your PostgreSQL service is running, activate `.venv`, and run:

```bash
python -c "import psycopg; from config import settings; c = psycopg.connect(settings.database_url); print(c.execute('SELECT 1').fetchone()); c.close()"
```

Expected Output
{: .label .label-green }
```text
(1,)
```

If that prints `(1,)`, you are ready to build [Raw SQL CRUD (`psycopg`)]({{ '/fastapi/raw-sql-crud/' | relative_url }})!
