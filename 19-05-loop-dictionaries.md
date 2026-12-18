---
layout: page
title: Loop Dictionary Items
permalink: /loop-dictionary-items/
nav_order: 5
parent: Dictionaries

---
# Loop Dictionary Items
We can loop through a dictionary using a for loop, by using `items()` method we can get both key and value.

## Syntax
```python
for key, value in mydict.items():
    print(key, value)
```
```python
student = {"name": "Anu", "age": 22, "course": "Python"}
for key, value in student.items():
    print(f"{key}: {value}")
```

Output
{: .label .label-green }
```text
name: Anu
age: 22
course: Python
```

## Looping a List of Dictonaries
While building a real world application most of the time the data comes in this format in Python. So understanding this is important.

```python
users = [
    {"name": "Anu", "role": "Developer"},
    {"name": "Rahul", "role": "Designer"},
    {"name": "Meera", "role": "Tester"},
]

for user in users:
    print(f"{user["name"]} - {user["role"]}")
```

Output
{: .label .label-green }
```text
Anu - Developer
Rahul - Designer
Meera - Tester
```