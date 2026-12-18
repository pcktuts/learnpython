---
layout: page
title: Intro to Databases
permalink: /postgresql/intro-to-databases/
nav_order: 2
---

# Introduction to Databases

## Why Do We Need a Database?

Suppose you store student records in a plain text file or spreadsheet. That works for 10 rows, but breaks down quickly in real applications:

* **Slow searching:** Finding one student among 1,000,000 rows in a text file is slow.
* **Concurrent users:** Two people editing the same file at the same time can overwrite or corrupt data.
* **No data rules:** Nothing stops someone from typing `"abc"` in an `age` column or leaving a required `email` blank.
* **Duplicate data:** Repeating department details on every student row wastes space and causes inconsistencies.

A **Database Management System (DBMS)** solves all of these problems by storing data in an organized, indexed, and safe way.

## What is an RDBMS?

**RDBMS** stands for **Relational Database Management System**. It stores data in **tables** made of **rows** (records) and **columns** (fields), and connects tables using **keys**.

Consider a `students` table:

| student_id | full_name | email | age | dept_id |
|:-----------|:----------|:------|:----|:--------|
| 1 | Anu Menon | anu@example.com | 20 | 1 |
| 2 | Rahul Nair | rahul@example.com | 21 | 1 |
| 3 | Meera Das | meera@example.com | 19 | 2 |

* **Table:** A collection of related data (`students`).
* **Row (Record):** One complete entry (`1, Anu Menon, anu@example.com, 20, 1`).
* **Column (Field):** One attribute (`full_name`, `age`).
* **Primary Key (`student_id`):** Uniquely identifies each row.
* **Foreign Key (`dept_id`):** Links a student to a row in the `departments` table.

## Why PostgreSQL?

* **Open-source and free** with an active global community.
* **Strict and reliable:** Strong data integrity, constraints, and full ACID transactions.
* **Feature-rich:** Supports standard **SQL** (Structured Query Language), JSON data, full-text search, and scales from small student projects to enterprise apps.
* **Cross-platform:** Runs smoothly on Windows, macOS, and Linux.
