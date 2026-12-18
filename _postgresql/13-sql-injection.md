---
layout: page
title: SQL Injection
permalink: /postgresql/sql-injection/
nav_order: 15
---

# SQL Injection (and How to Prevent It)

**SQL Injection (SQLi)** is a security vulnerability that happens when user input is pasted directly into a SQL query string. An attacker can type special SQL characters (like `'` or `--`) to change what your query does — bypassing logins, reading private data, or deleting tables.

---

## 1. The Vulnerable Code (What NOT to Do)

Suppose you ask a user for their email and build a query in Python using an f-string:

Bad practice — vulnerable to SQL injection
{: .label .label-red }
```python
email_input = input("Enter email: ")
query = f"SELECT student_id, full_name FROM students WHERE email = '{email_input}';"
cur.execute(query)
```

If a normal user types `anu@example.com`, the SQL is harmless:

```sql
SELECT student_id, full_name FROM students WHERE email = 'anu@example.com';
```

### What happens if an attacker types `' OR '1'='1`?

Your f-string produces this broken SQL:

```sql
SELECT student_id, full_name FROM students WHERE email = '' OR '1'='1';
```

Because `'1'='1'` is **always `TRUE`**, PostgreSQL ignores the email check and returns **every student in the table**:

Output
{: .label .label-red }
```text
 student_id |  full_name  
------------+-------------
          1 | Anu Menon
          2 | Rahul Nair
          3 | Meera Das
          4 | Arjun Kumar
          5 | Diya Thomas
          6 | Kiran Raj
```

In a real app, `' OR '1'='1` can bypass a login check or expose every user's data. In the worst case, input like `'; DROP TABLE students; --` can destroy data if multiple statements are allowed.

---

## 2. The Fix: Always Use Parameterized Queries

Never build SQL strings with `f"..."`, `.format()`, or `+`. Instead, pass user values separately as **parameters** (`%s` in `psycopg`):

Good practice — safe against SQL injection
{: .label .label-green }
```python
import psycopg

CONN_INFO = "dbname=college_db user=postgres password=your_password host=localhost"
email_input = "' OR '1'='1"  # Treated strictly as plain text, not SQL code

with psycopg.connect(CONN_INFO) as conn:
    with conn.cursor() as cur:
        cur.execute(
            "SELECT student_id, full_name FROM students WHERE email = %s;",
            (email_input,),
        )
        print("Matching rows:", cur.fetchall())
```

Example Output
{: .label .label-green }
```text
Matching rows: []
```

Because the value is sent separately from the SQL command, PostgreSQL searches literally for an email equal to `"' OR '1'='1"` and safely finds nothing.

---

## Quick Security Checklist
* **Always use parameterized queries** (`%s` placeholders in `psycopg`, or ORM methods).
* **Never concatenate user input** into SQL (`f"..."`, `+`, `%` string formatting).
* **Use least privilege:** In real apps, create a dedicated database user with only the permissions the app needs instead of connecting as the `postgres` superuser.
