---
layout: page
title: "JSON Files (Read & Generate)"
permalink: /json-files/
nav_order: 5
parent: Files
---

# Working with JSON Files (Read & Generate)

**JSON** (JavaScript Object Notation) is the most common format for APIs, config files, and lightweight data storage. Python's built-in **`json`** module converts directly between Python dictionaries/lists and JSON files.

---

## 1. Generate a JSON File (`json.dump`)

Use `json.dump()` to write a Python dictionary or list to a `.json` file. Pass `indent=4` to make it nicely formatted and human-readable:

```python
import json

data = {
    "course": "Full Stack Python",
    "instructor": "LPM",
    "students": [
        {"id": 1, "name": "Anu Menon", "active": True},
        {"id": 2, "name": "Rahul Nair", "active": False},
    ],
}

with open("course.json", "w", encoding="utf-8") as file:
    json.dump(data, file, indent=4, ensure_ascii=False)

print("course.json created successfully!")
```

Output
{: .label .label-green }
```text
course.json created successfully!
```

Generated `course.json` file contents:

```json
{
    "course": "Full Stack Python",
    "instructor": "LPM",
    "students": [
        {
            "id": 1,
            "name": "Anu Menon",
            "active": true
        },
        {
            "id": 2,
            "name": "Rahul Nair",
            "active": false
        }
    ]
}
```

> Notice how Python's `True` / `False` automatically become JSON's `true` / `false` (and `None` becomes `null`)!

---

## 2. Read a JSON File (`json.load`)

Use `json.load()` to parse a `.json` file back into native Python dictionaries and lists:

```python
import json

with open("course.json", "r", encoding="utf-8") as file:
    data = json.load(file)

print("Course:", data["course"])
for student in data["students"]:
    status = "Active" if student["active"] else "Inactive"
    print(f"- #{student['id']} {student['name']} ({status})")
```

Output
{: .label .label-green }
```text
Course: Full Stack Python
- #1 Anu Menon (Active)
- #2 Rahul Nair (Inactive)
```

---

## 3. Update a JSON File Safely (with Exception Handling)

In real apps (like your **Final Assignment Contact Manager**), you often **load → modify → save** while safely handling a missing or corrupted file:

```python
import json

FILE_PATH = "course.json"

try:
    with open(FILE_PATH, "r", encoding="utf-8") as file:
        data = json.load(file)
except FileNotFoundError:
    data = {"course": "Full Stack Python", "students": []}
except json.JSONDecodeError:
    print("Warning: JSON file is corrupted. Starting fresh.")
    data = {"course": "Full Stack Python", "students": []}

# Add a new student
data["students"].append({"id": 3, "name": "Meera Das", "active": True})

with open(FILE_PATH, "w", encoding="utf-8") as file:
    json.dump(data, file, indent=4, ensure_ascii=False)

print(f"Saved! Total students: {len(data['students'])}")
```

Output
{: .label .label-green }
```text
Saved! Total students: 3
```

---

## 4. `dump`/`load` vs `dumps`/`loads`

The trailing **`s`** stands for **string**:

| Function | Works With | Purpose |
|:---------|:-----------|:--------|
| `json.dump(obj, file)` | File object | Write Python object **to a JSON file** |
| `json.load(file)` | File object | Read JSON **from a file** into Python |
| `json.dumps(obj)` | String | Convert Python object **to a JSON string** |
| `json.loads(text)` | String | Parse a **JSON string** into Python |

```python
import json

user = {"name": "Diya", "skills": ["Python", "SQL"]}

json_text = json.dumps(user)
print("As JSON string:", json_text)

parsed_back = json.loads(json_text)
print("Name:", parsed_back["name"])
```

Output
{: .label .label-green }
```text
As JSON string: {"name": "Diya", "skills": ["Python", "SQL"]}
Name: Diya
```
