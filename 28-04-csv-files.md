---
layout: page
title: "CSV Files (Read & Generate)"
permalink: /csv-files/
nav_order: 4
parent: Files
---

# Working with CSV Files (Read & Generate)

A **CSV** (Comma-Separated Values) file stores tabular data like spreadsheets and database exports. Python includes the built-in **`csv`** module — no extra installation needed!

> **Tip:** Always pass `newline=""` and `encoding="utf-8"` when opening CSV files so Python handles line endings and symbols (like `₹`) properly across Windows, macOS, and Linux.

---

## 1. Generate a CSV File (`csv.writer`)

Use `csv.writer` when your data is stored as a **list of lists**:

```python
import csv

rows = [
    ["id", "name", "course", "score"],
    [1, "Anu Menon", "Python", 92],
    [2, "Rahul Nair", "FastAPI", 88],
    [3, "Meera Das", "React", 95],
]

with open("students.csv", "w", newline="", encoding="utf-8") as file:
    writer = csv.writer(file)
    writer.writerows(rows)

print("students.csv created successfully!")
```

Output
{: .label .label-green }
```text
students.csv created successfully!
```

Generated `students.csv` file contents:

```text
id,name,course,score
1,Anu Menon,Python,92
2,Rahul Nair,FastAPI,88
3,Meera Das,React,95
```

---

## 2. Generate a CSV File from Dictionaries (`csv.DictWriter`)

In real applications (like exporting contacts or orders), data is usually a **list of dictionaries**. Use `csv.DictWriter` for cleaner, column-name-safe code:

```python
import csv

contacts = [
    {"name": "Anu Menon", "phone": "9811122233", "city": "Kochi"},
    {"name": "Rahul Nair", "phone": "9844455566", "city": "Kozhikode"},
]

fieldnames = ["name", "phone", "city"]

with open("contacts.csv", "w", newline="", encoding="utf-8") as file:
    writer = csv.DictWriter(file, fieldnames=fieldnames)
    writer.writeheader()       # Writes the header row
    writer.writerows(contacts) # Writes all dictionary rows

print("contacts.csv created successfully!")
```

Output
{: .label .label-green }
```text
contacts.csv created successfully!
```

Generated `contacts.csv`:

```text
name,phone,city
Anu Menon,9811122233,Kochi
Rahul Nair,9844455566,Kozhikode
```

---

## 3. Read a CSV File (`csv.reader`)

Use `csv.reader` to read each row as a **list of strings** (`next(reader)` skips the header row):

```python
import csv

with open("students.csv", "r", newline="", encoding="utf-8") as file:
    reader = csv.reader(file)
    header = next(reader)
    print("Columns:", header)

    for row in reader:
        print(f"ID: {row[0]} | Name: {row[1]} | Course: {row[2]} | Score: {row[3]}")
```

Output
{: .label .label-green }
```text
Columns: ['id', 'name', 'course', 'score']
ID: 1 | Name: Anu Menon | Course: Python | Score: 92
ID: 2 | Name: Rahul Nair | Course: FastAPI | Score: 88
ID: 3 | Name: Meera Das | Course: React | Score: 95
```

> **Note:** Values read from CSV are always **strings**. Convert numbers with `int(row[3])` or `float(...)` before doing math!

---

## 4. Read a CSV File as Dictionaries (`csv.DictReader`)

`csv.DictReader` uses the first row as dictionary keys — much easier to read and less error-prone than index numbers like `row[1]`:

```python
import csv

with open("students.csv", "r", newline="", encoding="utf-8") as file:
    reader = csv.DictReader(file)
    for student in reader:
        score = int(student["score"])
        status = "Pass" if score >= 50 else "Fail"
        print(f"{student['name']} ({student['course']}): {score} - {status}")
```

Output
{: .label .label-green }
```text
Anu Menon (Python): 92 - Pass
Rahul Nair (FastAPI): 88 - Pass
Meera Das (React): 95 - Pass
```

---

## 5. Append a New Row to an Existing CSV

Open with mode `"a"` to add records without overwriting existing rows:

```python
import csv

new_student = [4, "Kiran Raj", "SQL", 90]

with open("students.csv", "a", newline="", encoding="utf-8") as file:
    writer = csv.writer(file)
    writer.writerow(new_student)

print("Row appended!")
```

Output
{: .label .label-green }
```text
Row appended!
```

---

## Quick Reference

| Task | Function / Class | Row Type |
|:-----|:-----------------|:---------|
| Write rows by position | `csv.writer` | `list` / `tuple` |
| Write rows by column name | `csv.DictWriter` | `dict` |
| Read rows by position | `csv.reader` | `list[str]` |
| Read rows by column name | `csv.DictReader` | `dict[str, str]` |
