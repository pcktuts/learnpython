---
layout: page
title: Access Dictionary Items
permalink: /access-dictionary-items/
nav_order: 1
parent: Dictionaries

---
# Access Dictionary Items
We can access dict items in 2 ways.
* Using key name
* using `get()` method

```python
student = {"name": "Anu", "age": 22, "course": "Python"}

print(student["name"])
print(student.get("course"))
print(student.get("grade"))  # Returns None instead of raising KeyError
```

Output
{: .label .label-green }
```text
Anu
Python
None
```

## What happens if key doesn't exists
Python will throw an error

error
{: .label .label-red }

```python
student = {"name": "Anu", "age": 22, "course": "Python"}
print(student["grade"])
```

Output
{: .label .label-red }
```text
Traceback (most recent call last):
  File "main.py", line 2, in <module>
    print(student["grade"])
          ~~~~~~~^^^^^^^^^
KeyError: 'grade'
```

## Print all keys in a dict
Using the `keys()` method we can print all the keys in a dict.

```python
student = {"name": "Anu", "age": 22, "course": "Python"}
print(student.keys())
```

Output
{: .label .label-green }
```text
dict_keys(['name', 'age', 'course'])
```

## Print all items in a dict
Using the `items()` method we can get each items in a dict as a `tuple`

```python
student = {"name": "Anu", "age": 22, "course": "Python"}
print(student.items())
```

Output
{: .label .label-green }
```text
dict_items([('name', 'Anu'), ('age', 22), ('course', 'Python')])
```

## Check if a keys exists in a dict
We can use `in` operator to check if a keys exists in a dict. This is a good practice before accessing dict so that we can avoid the error.

```python
student = {"name": "Anu", "age": 22, "course": "Python"}
if "course" in student:
    print("Course:", student["course"])
```

Output
{: .label .label-green }
```text
Course: Python
```
