---
layout: page
title: "Generators & yield"
permalink: /generators-yield/
nav_order: 2
parent: Advanced Python
---

# Generators & `yield`

Normally, a function builds an **entire list in memory** and returns it all at once with `return`. A **generator** uses **`yield`** to produce **one item at a time** — saving huge amounts of memory when working with large datasets or files!

| Feature | Normal Function (`return`) | Generator (`yield`) |
|:--------|:---------------------------|:--------------------|
| Returns | One value (exits immediately) | Pauses & yields values one by one |
| Memory usage | Stores **all** items in RAM | Stores **1** item at a time (lazy!) |
| Can loop with `for`? | Only if it returns a collection | **Yes!** |

---

## 1. Your First Generator Function

```python
def countdown(start: int):
    while start > 0:
        yield start  # Pauses here and sends value back!
        start -= 1


for number in countdown(3):
    print(number)
```

Output
{: .label .label-green }
```text
3
2
1
```

---

## 2. Getting Values One by One with `next()`

Every generator remembers where it paused until it runs out of values (then raises `StopIteration`):

```python
def greetings():
    yield "Hello"
    yield "Vanakkam"
    yield "Namaskaram"


gen = greetings()
print(next(gen))
print(next(gen))
print(next(gen))
```

Output
{: .label .label-green }
```text
Hello
Vanakkam
Namaskaram
```

---

## 3. Generator Expression vs List Comprehension (Memory!)

Use parentheses **`(...)`** instead of square brackets **`[...]`** to create a generator expression in one line:

```python
import sys

nums_list = [x * x for x in range(100_000)]
nums_gen = (x * x for x in range(100_000))

print("List size (bytes)     :", sys.getsizeof(nums_list))
print("Generator size (bytes):", sys.getsizeof(nums_gen))
print("First 3 from generator:", [next(nums_gen) for _ in range(3)])
```

Output (sample run)
{: .label .label-green }
```text
List size (bytes)     : 800984
Generator size (bytes): 216
First 3 from generator: [0, 1, 4]
```

> **800 KB vs 216 bytes!** With 10 million rows, a list could crash your server RAM while a generator stays tiny.

---

## 4. Real-World Example: Filtering Logs Lazily

```python
def find_errors(lines):
    for line in lines:
        if "ERROR" in line:
            yield line


log_lines = [
    "INFO Server started",
    "ERROR Database connection failed",
    "INFO Retrying...",
    "ERROR Timeout waiting for API",
]

for err in find_errors(log_lines):
    print("Found:", err)
```

Output
{: .label .label-green }
```text
Found: ERROR Database connection failed
Found: ERROR Timeout waiting for API
```

---

## Where You'll Use `yield` Next
* **FastAPI Dependencies:** `def get_db(): db = SessionLocal(); try: yield db; finally: db.close()` (creates a DB session, gives it to your route, then closes it automatically!)
* **pytest Fixtures:** Setup → `yield resource` → cleanup.
* **Big File / Stream Processing:** Reading multi-GB CSV or log files line by line without running out of RAM.
