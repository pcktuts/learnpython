---
layout: page
title: Change Dictionary Items
permalink: /change-dictionary-items/
nav_order: 2
parent: Dictionaries

---
# Change Dictionary Items

We can update a dict in two ways.
* Update using keys `mydict['my_key'] = "new value"`
* Update using the `update()` method


## Update using keys

```python
car = {"brand": "Maruti", "model": "Swift", "year": 2020}
car["year"] = 2024
print(car)
```

Output
{: .label .label-green }
```text
{'brand': 'Maruti', 'model': 'Swift', 'year': 2024}
```

## Update using the `update()` method
The arugment to `update()` method must be a dict as well.

```python
car = {"brand": "Maruti", "model": "Swift", "year": 2020}
car.update({"year": 2024, "model": "Baleno"})
print(car)
```

Output
{: .label .label-green }
```text
{'brand': 'Maruti', 'model': 'Baleno', 'year': 2024}
```
