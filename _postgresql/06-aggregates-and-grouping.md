---
layout: page
title: Aggregates & Grouping
permalink: /postgresql/aggregates-and-grouping/
nav_order: 7
---

# Aggregate Functions and `GROUP BY`

**Aggregate functions** compute a single summary value across multiple rows.

| Function | Purpose |
|:---------|:--------|
| `COUNT(*)` | Number of rows |
| `SUM(col)` | Total of numeric values |
| `AVG(col)` | Average value |
| `MIN(col)` | Minimum value |
| `MAX(col)` | Maximum value |

---

## Basic Aggregates

```sql
SELECT
    COUNT(*) AS total_students,
    MIN(age) AS youngest,
    MAX(age) AS oldest,
    ROUND(AVG(age), 1) AS average_age
FROM students;
```

Output
{: .label .label-green }
```text
 total_students | youngest | oldest | average_age 
----------------+----------+--------+-------------
              6 |       19 |     22 |        20.5
```

Note: `COUNT(col)` ignores `NULL` values, whereas `COUNT(*)` counts all rows:

```sql
SELECT
    COUNT(*) AS total_rows,
    COUNT(dept_id) AS students_with_dept
FROM students;
```

Output
{: .label .label-green }
```text
 total_rows | students_with_dept 
------------+--------------------
          6 |                  5
```

---

## Grouping Rows (`GROUP BY`)

Use `GROUP BY` to compute aggregates **per category** (for example, number of students in each `dept_id`):

```sql
SELECT
    dept_id,
    COUNT(*) AS student_count,
    ROUND(AVG(age), 1) AS avg_age
FROM students
WHERE dept_id IS NOT NULL
GROUP BY dept_id
ORDER BY dept_id;
```

Output
{: .label .label-green }
```text
 dept_id | student_count | avg_age 
---------+---------------+---------
       1 |             3 |    20.3
       2 |             1 |    19.0
       3 |             1 |    22.0
```

---

## Filtering Groups (`HAVING`)

* `WHERE` filters **rows** *before* grouping.
* `HAVING` filters **groups** *after* grouping.

Find departments that have **more than 1** student:

```sql
SELECT
    dept_id,
    COUNT(*) AS student_count
FROM students
WHERE dept_id IS NOT NULL
GROUP BY dept_id
HAVING COUNT(*) > 1;
```

Output
{: .label .label-green }
```text
 dept_id | student_count 
---------+---------------
       1 |             3
```
