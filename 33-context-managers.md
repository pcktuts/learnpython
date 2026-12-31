---
layout: page
title: "Context Managers (with)"
permalink: /context-managers/
nav_order: 4
parent: Advanced Python
---

# Context Managers (`with` Statement)

You already used **`with open("file.txt") as f:`** in the [Files]({{ '/files/' | relative_url }}) section! A **context manager** guarantees **setup** runs when entering a block and **cleanup** *always* runs when leaving — even if an exception happens!

---

## 1. Custom Context Manager Using `@contextmanager` (Easiest Way!)

Notice how this combines **two** things you just learned: a **decorator** (`@contextmanager`) and **`yield`**!

```python
from contextlib import contextmanager


@contextmanager
def open_session(name: str):
    print(f"[SETUP] Opening session for {name}")
    try:
        yield name  # Runs the code inside the 'with' block
    finally:
        print(f"[CLEANUP] Closing session for {name}")


with open_session("Anu") as user:
    print(f"Doing work for {user}...")
```

Output
{: .label .label-green }
```text
[SETUP] Opening session for Anu
Doing work for Anu...
[CLEANUP] Closing session for Anu
```

---

## 2. Cleanup Still Runs Even If an Error Occurs!

```python
from contextlib import contextmanager


@contextmanager
def safe_task(label: str):
    print(f"Starting: {label}")
    try:
        yield
    finally:
        print(f"Cleanup done for: {label}")


try:
    with safe_task("Import CSV"):
        raise ValueError("Bad row found!")
except ValueError as err:
    print("Caught:", err)
```

Output
{: .label .label-green }
```text
Starting: Import CSV
Cleanup done for: Import CSV
Caught: Bad row found!
```

---

## 3. Class-Based Context Manager (`__enter__` & `__exit__`)

Under the hood, every `with` statement calls two dunder methods: **`__enter__()`** and **`__exit__()`**:

```python
import time


class Timer:
    def __enter__(self):
        self.start = time.perf_counter()
        return self

    def __exit__(self, exc_type, exc_val, exc_tb):
        elapsed = (time.perf_counter() - self.start) * 1000
        print(f"Elapsed: {elapsed:.2f} ms")
        return False  # Do not hide exceptions


with Timer():
    total = sum(range(100_000))
    print("Sum:", total)
```

Output (sample run)
{: .label .label-green }
```text
Sum: 4999950000
Elapsed: 1.95 ms
```

---

## Real-World Uses of `with`
* Files: `with open(...) as f:`
* Database transactions: `with engine.begin() as conn:`
* Thread locks: `with lock:`
* Temporary test setups in `pytest`
