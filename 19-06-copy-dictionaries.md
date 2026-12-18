---
layout: page
title: Copy Dictionary
permalink: /copy-dictionary/
nav_order: 6
parent: Dictionaries

---
# Copy Dictionary
We cannot directly copy a dict by `dict1 = dict2` because `dict2` is pointing to `dict1` so changes in `dict1` will affect `dict2` as well.

We can copy a dict in 2 ways.
* `copy()` method
* `dict()` method

## `copy()` method

```python
dict1 = {"brand": "Maruti", "model": "Swift"}
dict2 = dict1.copy()
dict2["model"] = "Baleno"

print("dict1:", dict1)
print("dict2:", dict2)
```

Output
{: .label .label-green }
```text
dict1: {'brand': 'Maruti', 'model': 'Swift'}
dict2: {'brand': 'Maruti', 'model': 'Baleno'}
```

## `dict()` method

```python
dict1 = {"brand": "Maruti", "model": "Swift"}
dict2 = dict(dict1)
dict2["model"] = "Baleno"

print("dict1:", dict1)
print("dict2:", dict2)
```

Output
{: .label .label-green }
```text
dict1: {'brand': 'Maruti', 'model': 'Swift'}
dict2: {'brand': 'Maruti', 'model': 'Baleno'}
```