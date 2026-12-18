---
layout: page
title: Databases & Tables
permalink: /postgresql/databases-and-tables/
nav_order: 4
has_children: true
---

# Databases, Data Types, and Tables

A single PostgreSQL server can hold many separate **databases** (for example `college_db`, `shop_db`), and each database holds **tables**.

## Creating and Switching Databases

```sql
CREATE DATABASE demo_db;
```

In `psql`, switch into `demo_db`:

```sql
\c demo_db
```

In **pgAdmin 4**, right-click **demo_db** in the sidebar and open **Query Tool** so your queries run inside `demo_db`.

To delete a database completely:

warning, this deletes all tables and data inside it
{: .label .label-red }
```sql
DROP DATABASE demo_db;
```

---

## Common PostgreSQL Data Types

| Data Type | Purpose | Example |
|:----------|:--------|:--------|
| `INTEGER` / `INT` | Whole numbers | `21`, `100` |
| `SERIAL` | Auto-incrementing whole number (for IDs) | `1`, `2`, `3` |
| `VARCHAR(n)` | Text up to `n` characters | `'Anu Menon'` |
| `TEXT` | Unlimited-length text | `'Long description...'` |
| `NUMERIC(p, s)` | Exact decimal numbers (money, prices) | `NUMERIC(10, 2)` → `1499.50` |
| `BOOLEAN` | True or false | `TRUE`, `FALSE` |
| `DATE` | Calendar date (`YYYY-MM-DD`) | `'2026-06-10'` |
| `TIMESTAMP` | Date + time | `'2026-06-10 14:30:00'` |

---

## Creating a Table (`CREATE TABLE`)

```sql
CREATE TABLE students (
    student_id SERIAL PRIMARY KEY,
    full_name VARCHAR(100) NOT NULL,
    age INT,
    is_active BOOLEAN DEFAULT TRUE,
    joined_on DATE DEFAULT CURRENT_DATE
);
```

To inspect the table structure in `psql`:

```sql
\d students
```

## Modifying and Deleting Tables

Add a new column with `ALTER TABLE`:

```sql
ALTER TABLE students
ADD COLUMN city VARCHAR(50);
```

Remove a column:

```sql
ALTER TABLE students
DROP COLUMN city;
```

Delete a table permanently with `DROP TABLE`:

```sql
DROP TABLE students;
```
