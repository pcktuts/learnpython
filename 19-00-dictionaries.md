---
layout: page
title: Dictionaries
permalink: /dictionaries/
nav_order: 19
has_children: true

---
# Dictionaries
Dictionaries are key value type data structures in Python. So far the `lists` that we learned has an index to access it's individual elements in it, the index was a numerical value but here the keys are string.

## Syntax
```python
my_dict = {
    "key1": "value1",
    "key2": 23
}
```

## Example 

```python
student = {
    "name": "Anu",
    "age": 22,
    "course": "Python"
}
print(student)
```

Output
{: .label .label-green }
```text
{'name': 'Anu', 'age': 22, 'course': 'Python'}
```

## Properties of Dictionary

* From Python version `3.7` Dictionaries are ordered.
* Changable - We can change, add or remove elements.
* Duplicate keys are not allowed.
* It can contain any kind of data types(string, int, float, list etc)
* The type of a dict is `<class 'dict'>`

```python
student = {
    "name": "Anu",
    "age": 22,
    "enrolled": True,
    "skills": ["Python", "SQL"]
}

print(student)
print(type(student))
```

Output
{: .label .label-green }
```text
{'name': 'Anu', 'age': 22, 'enrolled': True, 'skills': ['Python', 'SQL']}
<class 'dict'>
```