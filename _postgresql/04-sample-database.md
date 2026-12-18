---
layout: page
title: Sample Database
permalink: /postgresql/sample-database/
nav_order: 5
---

# Sample Database Setup (`college_db`)

Before moving on to querying, filtering, aggregates, and joins, let's create a small practice database called **`college_db`** with 4 connected tables:

* `departments`
* `students`
* `courses`
* `enrollments`

## Step 1: Create the Database

Run this first in `psql` or pgAdmin 4:

```sql
CREATE DATABASE college_db;
```

Then **switch to `college_db`**:
* In `psql`: run `\c college_db`
* In **pgAdmin 4**: expand **Databases → college_db → Query Tool**

---

## Step 2: Create Tables & Insert Sample Data

Copy and run this complete script inside `college_db`:

```sql
-- Drop tables if re-running from scratch
DROP TABLE IF EXISTS enrollments;
DROP TABLE IF EXISTS courses;
DROP TABLE IF EXISTS students;
DROP TABLE IF EXISTS departments;

-- 1. Departments
CREATE TABLE departments (
    dept_id SERIAL PRIMARY KEY,
    dept_name VARCHAR(100) NOT NULL UNIQUE,
    building VARCHAR(50) NOT NULL
);

-- 2. Students
CREATE TABLE students (
    student_id SERIAL PRIMARY KEY,
    full_name VARCHAR(100) NOT NULL,
    email VARCHAR(120) NOT NULL UNIQUE,
    age INT NOT NULL CHECK (age >= 16),
    dept_id INT REFERENCES departments(dept_id),
    enrolled_on DATE NOT NULL DEFAULT CURRENT_DATE,
    is_active BOOLEAN NOT NULL DEFAULT TRUE
);

-- 3. Courses
CREATE TABLE courses (
    course_id SERIAL PRIMARY KEY,
    course_name VARCHAR(100) NOT NULL,
    credits INT NOT NULL CHECK (credits BETWEEN 1 AND 6),
    dept_id INT NOT NULL REFERENCES departments(dept_id)
);

-- 4. Enrollments (connects students and courses)
CREATE TABLE enrollments (
    enrollment_id SERIAL PRIMARY KEY,
    student_id INT NOT NULL REFERENCES students(student_id) ON DELETE CASCADE,
    course_id INT NOT NULL REFERENCES courses(course_id) ON DELETE CASCADE,
    grade VARCHAR(2) CHECK (grade IN ('A', 'B', 'C', 'D', 'F')),
    UNIQUE (student_id, course_id)
);

-- Seed Departments
INSERT INTO departments (dept_name, building) VALUES
    ('Computer Science', 'Block A'),
    ('Electronics', 'Block B'),
    ('Mathematics', 'Block C'),
    ('Mechanical', 'Block D');

-- Seed Students (note: Kiran has NULL dept_id to practice NULL/JOIN cases)
INSERT INTO students (full_name, email, age, dept_id, enrolled_on, is_active) VALUES
    ('Anu Menon', 'anu@example.com', 20, 1, '2026-06-10', TRUE),
    ('Rahul Nair', 'rahul@example.com', 21, 1, '2026-06-11', TRUE),
    ('Meera Das', 'meera@example.com', 19, 2, '2026-06-12', TRUE),
    ('Arjun Kumar', 'arjun@example.com', 22, 3, '2026-06-14', FALSE),
    ('Diya Thomas', 'diya@example.com', 20, 1, '2026-06-15', TRUE),
    ('Kiran Raj', 'kiran@example.com', 21, NULL, '2026-06-16', TRUE);

-- Seed Courses
INSERT INTO courses (course_name, credits, dept_id) VALUES
    ('PostgreSQL Basics', 4, 1),
    ('Python Programming', 4, 1),
    ('Digital Electronics', 3, 2),
    ('Linear Algebra', 3, 3);

-- Seed Enrollments
INSERT INTO enrollments (student_id, course_id, grade) VALUES
    (1, 1, 'A'),
    (1, 2, 'A'),
    (2, 1, 'B'),
    (3, 3, 'A'),
    (4, 4, 'C'),
    (5, 2, 'B');
```

---

## Step 3: Verify Your Data

Run this query to confirm everything loaded properly:

```sql
SELECT
    (SELECT COUNT(*) FROM departments) AS departments,
    (SELECT COUNT(*) FROM students) AS students,
    (SELECT COUNT(*) FROM courses) AS courses,
    (SELECT COUNT(*) FROM enrollments) AS enrollments;
```

Output
{: .label .label-green }
```text
 departments | students | courses | enrollments 
-------------+----------+---------+-------------
           4 |        6 |       4 |           6
```
