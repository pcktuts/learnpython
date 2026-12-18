---
layout: page
title: Filtering & Sorting
permalink: /postgresql/filtering-and-sorting/
nav_order: 1
parent: CRUD Operations
---

# Filtering, Sorting, and Limiting Results

## Filtering with `WHERE`

Use `WHERE` to select only rows matching a condition.

```sql
SELECT full_name, age, is_active
FROM students
WHERE age >= 21 AND is_active = TRUE;
```

Output
{: .label .label-green }
```text
 full_name  | age | is_active 
------------+-----+-----------
 Rahul Nair |  21 | t
 Kiran Raj  |  21 | t
```

---

## `IN`, `BETWEEN`, and `IS NULL`

* `IN (...)`: matches any value in a list.
* `BETWEEN a AND b`: inclusive range check.
* `IS NULL` / `IS NOT NULL`: checks for missing (`NULL`) values (never use `= NULL`).

```sql
SELECT full_name, dept_id
FROM students
WHERE dept_id IN (1, 2);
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

Find students not assigned to any department yet:

```sql
SELECT full_name, email
FROM students
WHERE dept_id IS NULL;
```

Output
{: .label .label-green }
```text
 full_name |       email       
-----------+-------------------
 Kiran Raj | kiran@example.com
```

---

## Pattern Matching with `LIKE` and `ILIKE`

* `%` matches zero or more characters.
* `_` matches a single character.
* **`ILIKE`** is a PostgreSQL keyword for **case-insensitive** pattern matching.

```sql
SELECT full_name
FROM students
WHERE full_name ILIKE '%anu%' OR full_name ILIKE 'd%';
```

Output
{: .label .label-green }
```text
  full_name  
-------------
 Anu Menon
 Diya Thomas
```

---

## Sorting (`ORDER BY`) and Pagination (`LIMIT`, `OFFSET`)

Sort students from oldest to youngest, breaking ties alphabetically:

```sql
SELECT full_name, age
FROM students
ORDER BY age DESC, full_name ASC
LIMIT 3;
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

Use `OFFSET` to skip rows (useful for page 2, page 3, etc.):

```sql
SELECT full_name, age
FROM students
ORDER BY student_id
LIMIT 2 OFFSET 2;
```

Output
{: .label .label-green }
```text
  full_name  | age 
-------------+-----
 Meera Das   |  19
 Arjun Kumar |  22
```
