---
layout: page
title: CRUD Operations
permalink: /postgresql/crud-operations/
nav_order: 6
has_children: true
---

# CRUD Operations (`INSERT`, `SELECT`, `UPDATE`, `DELETE`)

Almost every database application revolves around four basic operations known as **CRUD**:

| Operation | SQL Command | Purpose |
|:----------|:------------|:--------|
| **C**reate | `INSERT` | Add new rows |
| **R**ead | `SELECT` | Fetch rows |
| **U**pdate | `UPDATE` | Modify existing rows |
| **D**elete | `DELETE` | Remove rows |

All examples below use the `college_db` tables from [Sample Database]({{ '/postgresql/sample-database/' | relative_url }}).

---

## 1. Read Data (`SELECT`)

Fetch all columns from `departments`:

```sql
SELECT * FROM departments;
```

Output
{: .label .label-green }
```text
 dept_id |    dept_name     | building 
---------+------------------+----------
       1 | Computer Science | Block A
       2 | Electronics      | Block B
       3 | Mathematics      | Block C
       4 | Mechanical       | Block D
```

Fetch only specific columns and rename them in the output with `AS`:

```sql
SELECT full_name AS student_name, age
FROM students;
```

Output
{: .label .label-green }
```text
 student_name | age 
--------------+-----
 Anu Menon    |  20
 Rahul Nair   |  21
 Meera Das    |  19
 Arjun Kumar  |  22
 Diya Thomas  |  20
 Kiran Raj    |  21
```

---

## 2. Insert Data (`INSERT INTO`)

Insert a new student and return the created row immediately using `RETURNING *` (a handy PostgreSQL feature):

```sql
INSERT INTO students (full_name, email, age, dept_id)
VALUES ('Neha Varma', 'neha@example.com', 20, 2)
RETURNING student_id, full_name, dept_id;
```

Output
{: .label .label-green }
```text
 student_id | full_name  | dept_id 
------------+------------+---------
          7 | Neha Varma |       2
```

---

## 3. Update Data (`UPDATE`)

Always include a `WHERE` clause in `UPDATE` — without `WHERE`, **every row in the table** will be updated!

```sql
UPDATE students
SET age = 21, dept_id = 1
WHERE email = 'neha@example.com'
RETURNING student_id, full_name, age, dept_id;
```

Output
{: .label .label-green }
```text
 student_id | full_name  | age | dept_id 
------------+------------+-----+---------
          7 | Neha Varma |  21 |       1
```

---

## 4. Delete Data (`DELETE`)

Always include a `WHERE` clause in `DELETE` as well — without `WHERE`, all rows in the table are deleted!

```sql
DELETE FROM students
WHERE email = 'neha@example.com'
RETURNING student_id, full_name;
```

Output
{: .label .label-green }
```text
 student_id | full_name  
------------+------------
          7 | Neha Varma
```
