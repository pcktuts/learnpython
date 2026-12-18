---
layout: page
title: Nested Dictionaries
permalink: /nested-dictionaries/
nav_order: 7
parent: Dictionaries

---
# Nested Dictionaries
A dictionary containing another dictionary is called a nested dictionary. A dictionary can contain any valid Python data types nested upto any level. Understanding nested data structures is really important in building real world applications.

```python
students = {
    "student1": {"name": "Anu", "age": 22},
    "student2": {"name": "Rahul", "age": 24},
}

print(students["student1"]["name"])
print(students["student2"]["age"])
```

Output
{: .label .label-green }
```text
Anu
24
```
