---
layout: page
title: "Basic async & await"
permalink: /basic-async-await/
nav_order: 3
parent: Advanced Python
---

# Basic `async` & `await`

When your program waits for something **outside the CPU** (a database query, API call, or timer), normal Python just sits idle. With **`async` / `await`**, Python can pause one waiting task and work on another!

> Think of a **waiter** taking orders from 3 tables instead of standing still in front of the kitchen waiting for Table 1's food.

---

## 1. Your First `async` Function (Coroutine)

* Add **`async def`** to define an asynchronous function.
* Use **`await`** to pause until an async operation finishes.
* Start it from normal Python using **`asyncio.run(...)`**.

```python
import asyncio


async def greet() -> None:
    print("Hello...")
    await asyncio.sleep(0.5)  # Non-blocking wait
    print("...Welcome to Python async!")


asyncio.run(greet())
```

Output
{: .label .label-green }
```text
Hello...
...Welcome to Python async!
```

---

## 2. Running Tasks One-by-One vs Together (`asyncio.gather`)

Calling `await` three times separately still runs them **one after another**. Use **`asyncio.gather()`** to run them **concurrently**:

```python
import asyncio
import time


async def fetch_data(name: str, delay: float) -> str:
    print(f"Start fetching {name}")
    await asyncio.sleep(delay)
    print(f"Finished {name}")
    return f"{name} data"


async def main() -> None:
    start = time.perf_counter()
    results = await asyncio.gather(
        fetch_data("Users", 0.5),
        fetch_data("Orders", 0.5),
        fetch_data("Stats", 0.5),
    )
    elapsed = time.perf_counter() - start
    print("Results:", results)
    print(f"Total time: {elapsed:.2f}s (instead of 1.50s!)")


asyncio.run(main())
```

Output (sample run)
{: .label .label-green }
```text
Start fetching Users
Start fetching Orders
Start fetching Stats
Finished Users
Finished Orders
Finished Stats
Results: ['Users data', 'Orders data', 'Stats data']
Total time: 0.51s (instead of 1.50s!)
```

---

## 3. Two Rules Beginners Must Remember
1. **You can only use `await` inside an `async def` function.**
2. **Never put blocking calls (`time.sleep()`, sync `requests.get()`) inside `async def`** — use async equivalents (`asyncio.sleep()`, `httpx.AsyncClient`) instead!

---

## Want the Full Deep Dive?
When you reach FastAPI & backend scaling, check out the visual guide in **Advanced Backend**:
* [Async, Multithreading, Parallelism & the GIL]({{ '/advanced-backend/concurrency-parallelism-gil/' | relative_url }}) *(with architecture diagrams, `threading.Lock`, `multiprocessing`, and benchmarks!)*
