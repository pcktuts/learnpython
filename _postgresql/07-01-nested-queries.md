---
layout: page
title: Nested Queries
permalink: /postgresql/nested-queries/
nav_order: 9
---

# Nested Queries (Subqueries)

A **nested query** (also called a **subquery**) is a `SELECT` query written inside parentheses `(...)` inside another SQL query. PostgreSQL runs the inner query first and uses its result in the outer query.

All examples below use `college_db` from [Sample Database]({{ '/postgresql/sample-database/' | relative_url }}).

---

## 1. Subquery Returning a Single Value (`=`, `>`, `<`)

Suppose you want students whose age is **above the average age**. You cannot write `WHERE age > AVG(age)` directly, so you compute `AVG(age)` in an inner query:

```sql
SELECT full_name, age
FROM students
WHERE age > (
    SELECT AVG(age)
    FROM students
)
ORDER BY age DESC, full_name;
```

Output
{: .label .label-green }
```text
  full_name  | age 
-------------+-----
 Arjun Kumar |  22
 Kiran Raj   |  21
 Rahul Nair  |  21
```

---

## 2. Subquery Returning Multiple Values (`IN` / `NOT IN`)

When the inner query returns a list of values (one column, multiple rows), use `IN` or `NOT IN`.

Find students who are in departments located in `'Block A'` or `'Block B'`:

```sql
SELECT full_name, dept_id
FROM students
WHERE dept_id IN (
    SELECT dept_id
    FROM departments
    WHERE building IN ('Block A', 'Block B')
)
ORDER BY student_id;
```

Output
{: .label .label-green }
```text
  full_name  | dept_id 
-------------+---------
 Anu Menon   |       1
 Rahul Nair  |       1
 Meera Das   |       2
 Diya Thomas |       1
```

Find students who have **not** enrolled in any course:

```sql
SELECT full_name, email
FROM students
WHERE student_id NOT IN (
    SELECT student_id
    FROM enrollments
);
```

Output
{: .label .label-green }
```text
 full_name |       email       
-----------+-------------------
 Kiran Raj | kiran@example.com
```

> **Tip:** Be careful with `NOT IN` if the inner column can contain `NULL` — in SQL, `x NOT IN (1, NULL)` evaluates to unknown and returns no rows. When `NULL` is possible, prefer `NOT EXISTS` or add `WHERE col IS NOT NULL` inside the subquery.

---

## 3. Checking Existence with `EXISTS`

`EXISTS` returns `TRUE` as soon as the inner query finds at least one matching row.

Find departments that offer at least one course:

```sql
SELECT d.dept_name, d.building
FROM departments d
WHERE EXISTS (
    SELECT 1
    FROM courses c
    WHERE c.dept_id = d.dept_id
)
ORDER BY d.dept_id;
```

Output
{: .label .label-green }
```text
    dept_name     | building 
------------------+----------
 Computer Science | Block A
 Electronics      | Block B
 Mathematics      | Block C
```

---

## 4. Cleaner Alternative for Complex Nesting: `WITH` (CTE)

When a nested query starts getting hard to read, you can name it cleanly at the top using a `WITH` clause (Common Table Expression):

```sql
WITH dept_counts AS (
    SELECT dept_id, COUNT(*) AS total_students
    FROM students
    WHERE dept_id IS NOT NULL
    GROUP BY dept_id
)
SELECT d.dept_name, dc.total_students
FROM dept_counts dc
INNER JOIN departments d ON dc.dept_id = d.dept_id
ORDER BY dc.total_students DESC;
```

Output
{: .label .label-green }
```text
    dept_name     | total_students 
------------------+----------------
 Computer Science |              3
 Electronics      |              1
 Mathematics      |              1
```

---

## Subquery vs `JOIN`: Which Should You Use?

| Use a **Subquery** when... | Use a **`JOIN`** when... |
|:---------------------------|:-------------------------|
| You need to compare against an aggregate (`AVG`, `MAX`) | You need columns from **both** tables in the output |
| You are checking membership (`IN`, `NOT IN`, `EXISTS`) | You are combining related records (like `students` + `departments`) |
