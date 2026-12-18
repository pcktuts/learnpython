---
layout: page
title: Joins
permalink: /postgresql/joins/
nav_order: 8
---

# Joins

In a normalized database, related data lives in separate tables (`students` has `dept_id`, while `departments` has `dept_name`). **Joins** combine rows from two or more tables using a matching column.

## Visual Summary of Join Types

![SQL Join Types Overview: INNER, LEFT, RIGHT, and FULL OUTER JOIN]({{ '/assets/images/joins-overview.svg' | relative_url }})

![How students and departments rows match on dept_id]({{ '/assets/images/joins-table-mapping.svg' | relative_url }})

| Join Type | Returns |
|:----------|:--------|
| `INNER JOIN` | Only rows that match in **both** tables |
| `LEFT JOIN` | **All** rows from the left table + matching rows from the right (`NULL` if no match) |
| `RIGHT JOIN` | **All** rows from the right table + matching rows from the left (`NULL` if no match) |
| `FULL OUTER JOIN` | **All** rows from both tables (`NULL` where no match exists) |

---

## 1. `INNER JOIN`

Show each student along with their department name. Note that `Kiran Raj` (`dept_id IS NULL`) is excluded because there is no matching department:

```sql
SELECT s.full_name, d.dept_name, d.building
FROM students s
INNER JOIN departments d ON s.dept_id = d.dept_id
ORDER BY s.student_id;
```

Output
{: .label .label-green }
```text
  full_name  |    dept_name     | building 
-------------+------------------+----------
 Anu Menon   | Computer Science | Block A
 Rahul Nair  | Computer Science | Block A
 Meera Das   | Electronics      | Block B
 Arjun Kumar | Mathematics      | Block C
 Diya Thomas | Computer Science | Block A
```

---

## 2. `LEFT JOIN`

Include **all** students even if they do not have a department yet (`Kiran Raj` appears with `NULL` for `dept_name`):

```sql
SELECT s.full_name, d.dept_name
FROM students s
LEFT JOIN departments d ON s.dept_id = d.dept_id
ORDER BY s.student_id;
```

Output
{: .label .label-green }
```text
  full_name  |    dept_name     
-------------+------------------
 Anu Menon   | Computer Science
 Rahul Nair  | Computer Science
 Meera Das   | Electronics
 Arjun Kumar | Mathematics
 Diya Thomas | Computer Science
 Kiran Raj   | 
```

### Practical `LEFT JOIN` Pattern: Find Unmatched Rows

Find departments that currently have **zero** students:

```sql
SELECT d.dept_name, d.building
FROM departments d
LEFT JOIN students s ON d.dept_id = s.dept_id
WHERE s.student_id IS NULL;
```

Output
{: .label .label-green }
```text
 dept_name  | building 
------------+----------
 Mechanical | Block D
```

---

## 3. `RIGHT JOIN` and `FULL OUTER JOIN`

`RIGHT JOIN` keeps every row from the right table (`departments`), showing `Mechanical` even with no students:

```sql
SELECT s.full_name, d.dept_name
FROM students s
RIGHT JOIN departments d ON s.dept_id = d.dept_id
ORDER BY d.dept_id, s.student_id;
```

Output
{: .label .label-green }
```text
  full_name  |    dept_name     
-------------+------------------
 Anu Menon   | Computer Science
 Rahul Nair  | Computer Science
 Diya Thomas | Computer Science
 Meera Das   | Electronics
 Arjun Kumar | Mathematics
             | Mechanical
```

`FULL OUTER JOIN` keeps unmatched rows from **both** sides (`Kiran Raj` without a department and `Mechanical` without students):

```sql
SELECT s.full_name, d.dept_name
FROM students s
FULL OUTER JOIN departments d ON s.dept_id = d.dept_id
ORDER BY d.dept_id NULLS LAST, s.student_id;
```

Output
{: .label .label-green }
```text
  full_name  |    dept_name     
-------------+------------------
 Anu Menon   | Computer Science
 Rahul Nair  | Computer Science
 Diya Thomas | Computer Science
 Meera Das   | Electronics
 Arjun Kumar | Mathematics
             | Mechanical
 Kiran Raj   | 
```

---

## 4. Joining Multiple Tables

Join `enrollments` with both `students` and `courses` to see who is enrolled in which course and their grade:

![Multi-table join path from students through enrollments to courses]({{ '/assets/images/joins-multi-table.svg' | relative_url }})

```sql
SELECT
    s.full_name,
    c.course_name,
    c.credits,
    e.grade
FROM enrollments e
INNER JOIN students s ON e.student_id = s.student_id
INNER JOIN courses c ON e.course_id = c.course_id
ORDER BY s.full_name, c.course_name;
```

Output
{: .label .label-green }
```text
  full_name  |     course_name     | credits | grade 
-------------+---------------------+---------+-------
 Anu Menon   | PostgreSQL Basics   |       4 | A
 Anu Menon   | Python Programming  |       4 | A
 Arjun Kumar | Linear Algebra      |       3 | C
 Diya Thomas | Python Programming  |       4 | B
 Meera Das   | Digital Electronics |       3 | A
 Rahul Nair  | PostgreSQL Basics   |       4 | B
```
