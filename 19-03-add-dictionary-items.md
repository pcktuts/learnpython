---
layout: page
title: Add Dictionary Items
permalink: /add-dictionary-items/
nav_order: 3
parent: Dictionaries

---
# Add Dictionary Items

We can add new item to a dict in two ways
* Using new key index.
* Passing non existent keys to `update()` method

```python
car = {"brand": "Maruti", "model": "Swift"}

# Add using new key
car["year"] = 2024

# Add using update()
car.update({"color": "blue"})

print(car)
```

Output
{: .label .label-green }
```text
{'brand': 'Maruti', 'model': 'Swift', 'year': 2024, 'color': 'blue'}
```