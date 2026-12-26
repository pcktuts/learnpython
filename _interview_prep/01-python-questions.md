---
layout: page
title: Python Questions
permalink: /interview-prep/python/
nav_order: 2
---

# Python Interview Questions

Try answering each question yourself before clicking **Show Answer**.

---

### 1. List vs Tuple — What is the difference?
<details markdown="1">
<summary>Show Answer</summary>

* **`list`** (`[1, 2, 3]`) is **mutable** — you can add, remove, or change items.
* **`tuple`** (`(1, 2, 3)`) is **immutable** — fixed after creation, slightly faster/smaller, and can be used as a **dictionary key** (when all elements are hashable).

</details>

### 2. What is the difference between `is` and `==`?
<details markdown="1">
<summary>Show Answer</summary>

* **`==`** checks **value equality** (`[1, 2] == [1, 2]` → `True`).
* **`is`** checks **object identity** (same location in memory; `[1, 2] is [1, 2]` → `False`). Always use `is None` / `is not None` for `None` checks.

</details>

### 3. Explain mutable default argument pitfall in Python.
<details markdown="1">
<summary>Show Answer</summary>

Default arguments are evaluated **once** at function definition time, not on each call:

```python
# BAD: shares the same list across calls!
def add_item(x, items=[]):
    items.append(x)
    return items

# GOOD:
def add_item(x, items=None):
    if items is None:
        items = []
    items.append(x)
    return items
```

</details>

### 4. Shallow copy vs Deep copy?
<details markdown="1">
<summary>Show Answer</summary>

* **Shallow copy** (`list.copy()`, `copy.copy()`): creates a new outer container, but nested mutable objects are still **shared references**.
* **Deep copy** (`copy.deepcopy()`): recursively copies nested objects so mutating the copy never affects the original.

</details>

### 5. What are `*args` and `**kwargs`?
<details markdown="1">
<summary>Show Answer</summary>

* **`*args`** collects extra positional arguments into a **tuple**.
* **`**kwargs`** collects extra keyword arguments into a **dict**.

```python
def log(*args, **kwargs):
    print(args, kwargs)

log(1, 2, level="info")  # (1, 2) {'level': 'info'}
```

</details>

### 6. What is a list comprehension vs a generator expression?
<details markdown="1">
<summary>Show Answer</summary>

* **List comprehension** (`[x*2 for x in range(1000)]`) builds the entire list in memory immediately.
* **Generator expression** (`(x*2 for x in range(1000))`) yields values **lazily** one at a time, saving memory for large datasets.

</details>

### 7. What is a decorator in Python?
<details markdown="1">
<summary>Show Answer</summary>

A function that wraps another function to add behavior **without modifying its code** (like FastAPI's `@app.get("/")`, `@staticmethod`, or timing/auth wrappers):

```python
from functools import wraps

def shout(fn):
    @wraps(fn)
    def wrapper(*args, **kwargs):
        return fn(*args, **kwargs).upper()
    return wrapper

@shout
def greet(name):
    return f"hello {name}"
```

</details>

### 8. What is `yield` (generator function)?
<details markdown="1">
<summary>Show Answer</summary>

`yield` pauses a function and returns one value at a time while preserving local state — used for streaming large files and **FastAPI dependencies** like `get_db()` (`try: yield db finally: db.close()`).

</details>

### 9. How does dictionary lookup achieve `O(1)` average time?
<details markdown="1">
<summary>Show Answer</summary>

Python hashes each key (`hash(key)`) to compute an array bucket index in a **hash table**. That's why dictionary keys must be **hashable/immutable** (strings, ints, tuples of immutables — not lists).

</details>

### 10. `@staticmethod` vs `@classmethod` vs instance method?
<details markdown="1">
<summary>Show Answer</summary>

* **Instance method (`self`)**: accesses/modifies a specific object instance.
* **`@classmethod` (`cls`)**: receives the class itself (common for alternate constructors like `User.from_dict(...)`).
* **`@staticmethod`**: plain utility living inside the class namespace; receives neither `self` nor `cls`.

</details>

### 11. What is a context manager (`with` statement)?
<details markdown="1">
<summary>Show Answer</summary>

An object implementing `__enter__` and `__exit__` to guarantee setup and cleanup (closing files, DB connections, locks) even if an exception occurs:

```python
with open("notes.txt") as f:
    data = f.read()
```

</details>

### 12. What is the GIL (Global Interpreter Lock)?
<details markdown="1">
<summary>Show Answer</summary>

In standard CPython, the GIL allows only one thread to execute Python bytecode at a time.
* **I/O-bound tasks** (HTTP calls, DB queries): `asyncio` or threads work great (GIL is released during I/O wait).
* **CPU-bound tasks** (heavy math/image processing): use `multiprocessing` to leverage multiple CPU cores.

</details>

### 13. Explain `try / except / else / finally`.
<details markdown="1">
<summary>Show Answer</summary>

* **`try`**: risky code.
* **`except`**: runs **only if** a matching exception occurs.
* **`else`**: runs **only if** no exception occurred.
* **`finally`**: **always** runs (cleanup).

</details>

### 14. Why use virtual environments (`venv`)?
<details markdown="1">
<summary>Show Answer</summary>

`venv` isolates each project's Python packages and versions so upgrading `fastapi` or `sqlalchemy` for one project never breaks another project on the same machine.

</details>
