---
layout: page
title: Remove Dictionary Items
permalink: /remove-dictionary-items/
nav_order: 4
parent: Dictionaries

---
# Remove Dictionary Items
We can remove items from a dict in several ways
* `pop()`
* `popitem()`
* `del` 
* `clear()`

Let's see how each of these works with an example

## `pop()` will remove item with a specified key name

```python
car = {"brand": "Maruti", "model": "Swift", "year": 2024}
removed = car.pop("model")
print("Removed:", removed)
print(car)
```

Output
{: .label .label-green }
```text
Removed: Swift
{'brand': 'Maruti', 'year': 2024}
```

## `popitem()` will remove the last inserted item from version `3.7` before that it will be a random item.

```python
car = {"brand": "Maruti", "model": "Swift", "year": 2024}
last_item = car.popitem()
print("Removed:", last_item)
print(car)
```

Output
{: .label .label-green }
```text
Removed: ('year', 2024)
{'brand': 'Maruti', 'model': 'Swift'}
```

## `del` keyword removes item with a specified key. It can be also used to delete the entire dict from memory as well.

```python
car = {"brand": "Maruti", "model": "Swift", "year": 2024}
del car["model"]
print(car)
```

Output
{: .label .label-green }
```text
{'brand': 'Maruti', 'year': 2024}
```

## `clear()` empties the dict

```python
car = {"brand": "Maruti", "model": "Swift", "year": 2024}
car.clear()
print(car)
```

Output
{: .label .label-green }
```text
{}
```