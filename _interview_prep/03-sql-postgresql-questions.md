---
layout: page
title: SQL & PostgreSQL Questions
permalink: /interview-prep/sql/
nav_order: 4
---

# SQL & PostgreSQL Interview Questions

---

### 1. `INNER JOIN` vs `LEFT JOIN` vs `FULL OUTER JOIN`?
<details markdown="1">
<summary>Show Answer</summary>

* **`INNER JOIN`**: returns only matching rows from both tables.
* **`LEFT JOIN`**: returns **all** rows from the left table + matching right rows (`NULL` when no match — great for *"find customers with 0 orders"*).
* **`FULL OUTER JOIN`**: returns all rows from both tables, filling unmatched sides with `NULL`.

</details>

### 2. `WHERE` vs `HAVING`?
<details markdown="1">
<summary>Show Answer</summary>

* **`WHERE`** filters individual rows **before** grouping (cannot use `COUNT()`/`SUM()`).
* **`HAVING`** filters aggregated groups **after** `GROUP BY` (e.g., `HAVING COUNT(*) >= 2`).

</details>

### 3. `DELETE` vs `TRUNCATE` vs `DROP`?
<details markdown="1">
<summary>Show Answer</summary>

* **`DELETE`**: removes selected rows (`WHERE`), logged row-by-row, fires triggers, can be rolled back.
* **`TRUNCATE`**: quickly empties **all** rows of a table (keeps schema). In PostgreSQL it **can** also be rolled back inside a transaction!
* **`DROP`**: removes the **entire table definition** + data + indexes.

</details>

### 4. Query: Find the 2nd highest salary in `employees`.
<details markdown="1">
<summary>Show Answer</summary>

```sql
SELECT DISTINCT salary
FROM employees
ORDER BY salary DESC
LIMIT 1 OFFSET 1;
```

Or safely using a window function (handles ties cleanly):

```sql
SELECT salary
FROM (
    SELECT salary, DENSE_RANK() OVER (ORDER BY salary DESC) AS rnk
    FROM employees
) t
WHERE rnk = 2
LIMIT 1;
```

</details>

### 5. Query: Find duplicate emails in `users`.
<details markdown="1">
<summary>Show Answer</summary>

```sql
SELECT email, COUNT(*) AS cnt
FROM users
GROUP BY email
HAVING COUNT(*) > 1;
```

</details>

### 6. Query: Find students with NO enrollments.
<details markdown="1">
<summary>Show Answer</summary>

```sql
SELECT s.id, s.full_name
FROM students s
LEFT JOIN enrollments e ON e.student_id = s.id
WHERE e.id IS NULL;
```

</details>

### 7. What is an index, and when can it hurt performance?
<details markdown="1">
<summary>Show Answer</summary>

An index (usually **B-tree**) is a sorted lookup structure that speeds up `WHERE`, `JOIN`, and `ORDER BY` queries from `O(n)` full scans to `O(log n)`. It **slows down** `INSERT`/`UPDATE`/`DELETE` slightly and uses disk space, so index columns you frequently query — not every column.

</details>

### 8. What are ACID properties in transactions?
<details markdown="1">
<summary>Show Answer</summary>

* **Atomicity:** All steps succeed or all roll back (no half-transfers!).
* **Consistency:** Constraints (`CHECK`, `UNIQUE`, `FK`) remain valid before & after.
* **Isolation:** Concurrent transactions don't corrupt each other's reads/writes.
* **Durability:** Once committed, data survives crashes/power loss.

</details>

### 9. What is Normalization (`1NF`, `2NF`, `3NF`)?
<details markdown="1">
<summary>Show Answer</summary>

Organizing tables to minimize redundancy and update anomalies:
* **1NF:** Atomic values (no comma-separated lists in one cell).
* **2NF:** Every non-key column depends on the **whole** primary key.
* **3NF:** No transitive dependencies (non-key columns shouldn't depend on other non-key columns).

</details>

### 10. What is the N+1 query problem?
<details markdown="1">
<summary>Show Answer</summary>

Fetching `1` list query of `N` jobs, then running `N` extra queries inside a loop to load each job's recruiter (`1 + N` DB round-trips!). Fix using a **`JOIN`** or SQLAlchemy eager loading (`selectinload` / `joinedload`).

</details>

### 11. `PRIMARY KEY` vs `UNIQUE`?
<details markdown="1">
<summary>Show Answer</summary>

* **`PRIMARY KEY`**: **one** per table, implicitly `NOT NULL` + `UNIQUE`.
* **`UNIQUE`**: can have **multiple** per table, allows `NULL`s in standard SQL/PostgreSQL (unless `NOT NULL` is also specified).

</details>

### 12. How do you check why a SQL query is slow in PostgreSQL?
<details markdown="1">
<summary>Show Answer</summary>

Run **`EXPLAIN ANALYZE <query>;`** to inspect the real execution plan, actual row counts, timing, and whether PostgreSQL uses an `Index Scan` or a slow `Seq Scan` (full table scan).

</details>
