---
layout: page
title: Indexes
permalink: /postgresql/indexes/
nav_order: 13
---

# Indexes (`CREATE INDEX`)

Imagine looking for a topic in a 500-page textbook. Without an index at the back, you have to flip through every page one by one. With an index, you jump straight to the right page.

In PostgreSQL, an **index** works the exact same way — it speeds up `SELECT ... WHERE`, `ORDER BY`, and `JOIN` queries on large tables.

---

## Indexes You Already Get Automatically

PostgreSQL **automatically** creates indexes for:
* Every **`PRIMARY KEY`** column (e.g. `students.student_id`)
* Every **`UNIQUE`** column (e.g. `students.email`)

You can list existing indexes on `students` in `college_db`:

```sql
SELECT indexname, indexdef
FROM pg_indexes
WHERE tablename = 'students'
ORDER BY indexname;
```

Output
{: .label .label-green }
```text
     indexname      |                                   indexdef                                    
--------------------+-------------------------------------------------------------------------------
 students_email_key | CREATE UNIQUE INDEX students_email_key ON public.students USING btree (email)
 students_pkey      | CREATE UNIQUE INDEX students_pkey ON public.students USING btree (student_id)
```

---

## Creating an Index (`CREATE INDEX`)

Foreign key columns (like `students.dept_id`) do **not** get an automatic index in PostgreSQL. If you frequently filter or join on `dept_id`, create an index on it:

```sql
CREATE INDEX idx_students_dept_id
ON students(dept_id);
```

To verify it was added:

```sql
SELECT indexname
FROM pg_indexes
WHERE tablename = 'students'
ORDER BY indexname;
```

Output
{: .label .label-green }
```text
      indexname       
----------------------
 idx_students_dept_id
 students_email_key
 students_pkey
```

---

## Checking Query Plans with `EXPLAIN`

You can ask PostgreSQL how it plans to run a query using `EXPLAIN`:

```sql
EXPLAIN
SELECT full_name, email
FROM students
WHERE email = 'anu@example.com';
```

* **`Seq Scan` (Sequential Scan):** Reads the whole table row by row (fine for tiny tables like 6 rows).
* **`Index Scan`:** Jumps straight to matching rows using an index (much faster once a table grows to thousands or millions of rows).

---

## Dropping an Index

```sql
DROP INDEX IF EXISTS idx_students_dept_id;
```

## When Should You Add an Index?
* **Good candidates:** Foreign keys, columns frequently used in `WHERE`, `JOIN ... ON`, or `ORDER BY` on medium/large tables.
* **Avoid over-indexing:** Every index uses extra disk space and slightly slows down `INSERT`, `UPDATE`, and `DELETE` (because PostgreSQL must update the index too).
