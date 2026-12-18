---
layout: page
title: PostgreSQL with Python
permalink: /postgresql/postgresql-with-python/
nav_order: 14
---

# Using PostgreSQL from Python (`psycopg`)

Now that you know both **Python** and **PostgreSQL**, you can connect them together using **`psycopg`** (the standard modern PostgreSQL driver for Python 3.12–3.13).

---

## 1. Install `psycopg`

In your terminal (or virtual environment):

```bash
pip install "psycopg[binary]"
```

---

## 2. Query Data (`SELECT`) from `college_db`

Use `with psycopg.connect(...) as conn:` so the connection is closed automatically when done:

```python
import psycopg

CONN_INFO = "dbname=college_db user=postgres password=your_password host=localhost"

with psycopg.connect(CONN_INFO) as conn:
    with conn.cursor() as cur:
        dept_id = 1
        cur.execute(
            """
            SELECT full_name, email, age
            FROM students
            WHERE dept_id = %s
            ORDER BY full_name
            """,
            (dept_id,),
        )
        rows = cur.fetchall()

        for full_name, email, age in rows:
            print(f"{full_name} ({age}) - {email}")
```

Example Output (on `college_db`)
{: .label .label-green }
```text
Anu Menon (20) - anu@example.com
Diya Thomas (20) - diya@example.com
Rahul Nair (21) - rahul@example.com
```

---

## 3. Insert Data Safely (`INSERT` + `commit`)

Always pass user values as parameters (`%s` + tuple) so `psycopg` handles quoting and protects against **SQL injection**.

Bad practice — never use f-strings for SQL values
{: .label .label-red }
```python
# Unsafe! Vulnerable to SQL injection:
cur.execute(f"SELECT * FROM students WHERE email = '{user_email}'")
```

Good practice — always use parameterized queries
{: .label .label-green }
```python
import psycopg

CONN_INFO = "dbname=college_db user=postgres password=your_password host=localhost"

with psycopg.connect(CONN_INFO) as conn:
    with conn.cursor() as cur:
        cur.execute(
            """
            INSERT INTO students (full_name, email, age, dept_id)
            VALUES (%s, %s, %s, %s)
            RETURNING student_id, full_name
            """,
            ("Neha Varma", "neha@example.com", 20, 2),
        )
        new_student = cur.fetchone()
        conn.commit()
        print("Inserted:", new_student)
```

Example Output
{: .label .label-green }
```text
Inserted: (7, 'Neha Varma')
```
