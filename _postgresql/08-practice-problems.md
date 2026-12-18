---
layout: page
title: Practice Problems
permalink: /postgresql/practice-problems/
nav_order: 10
---

# Practice Problems (`college_db`)

Try solving each query on your local `college_db` database first before checking the solution.

---

## Problem 1: Active Students in Computer Science
List `full_name` and `email` of all active (`is_active = TRUE`) students in the `Computer Science` department, sorted alphabetically by `full_name`.

Expected Output
{: .label .label-green }
```text
  full_name  |      email       
-------------+------------------
 Anu Menon   | anu@example.com
 Diya Thomas | diya@example.com
 Rahul Nair  | rahul@example.com
```

<details markdown="1">
<summary>Show Solution</summary>

```sql
SELECT s.full_name, s.email
FROM students s
INNER JOIN departments d ON s.dept_id = d.dept_id
WHERE d.dept_name = 'Computer Science' AND s.is_active = TRUE
ORDER BY s.full_name;
```

</details>

---

## Problem 2: Student Count per Department (Including 0)
Display every `dept_name` and the number of students in that department, sorted from highest count to lowest.

Expected Output
{: .label .label-green }
```text
    dept_name     | student_count 
------------------+---------------
 Computer Science |             3
 Electronics      |             1
 Mathematics      |             1
 Mechanical       |             0
```

<details markdown="1">
<summary>Show Solution</summary>

```sql
SELECT d.dept_name, COUNT(s.student_id) AS student_count
FROM departments d
LEFT JOIN students s ON d.dept_id = s.dept_id
GROUP BY d.dept_id, d.dept_name
ORDER BY student_count DESC, d.dept_name;
```

</details>

---

## Problem 3: Students Not Enrolled in Any Course
Find the `full_name` and `email` of students who have zero entries in `enrollments`.

Expected Output
{: .label .label-green }
```text
 full_name |       email       
-----------+-------------------
 Kiran Raj | kiran@example.com
```

<details markdown="1">
<summary>Show Solution</summary>

```sql
SELECT s.full_name, s.email
FROM students s
LEFT JOIN enrollments e ON s.student_id = e.student_id
WHERE e.enrollment_id IS NULL;
```

</details>

---

## Problem 4: Total Credits per Student
Show each enrolled student's `full_name` and their `total_credits` across enrolled courses.

Expected Output
{: .label .label-green }
```text
  full_name  | total_credits 
-------------+---------------
 Anu Menon   |             8
 Diya Thomas |             4
 Rahul Nair  |             4
 Arjun Kumar |             3
 Meera Das   |             3
```

<details markdown="1">
<summary>Show Solution</summary>

```sql
SELECT s.full_name, SUM(c.credits) AS total_credits
FROM enrollments e
INNER JOIN students s ON e.student_id = s.student_id
INNER JOIN courses c ON e.course_id = c.course_id
GROUP BY s.student_id, s.full_name
ORDER BY total_credits DESC, s.full_name;
```

</details>

---

## Problem 5: Courses with Only `'A'` Grades or High Enrollment
List each `course_name` and how many students enrolled in it, showing only courses with **2 or more** enrollments.

Expected Output
{: .label .label-green }
```text
    course_name     | enrolled_count 
--------------------+----------------
 PostgreSQL Basics  |              2
 Python Programming |              2
```

<details markdown="1">
<summary>Show Solution</summary>

```sql
SELECT c.course_name, COUNT(e.enrollment_id) AS enrolled_count
FROM courses c
INNER JOIN enrollments e ON c.course_id = e.course_id
GROUP BY c.course_id, c.course_name
HAVING COUNT(e.enrollment_id) >= 2
ORDER BY c.course_name;
```

</details>
