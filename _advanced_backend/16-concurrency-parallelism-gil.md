---
layout: page
title: "Async, Multithreading & the GIL"
permalink: /advanced-backend/concurrency-parallelism-gil/
nav_order: 17
---

# Concurrency, Multithreading, Parallelism & the GIL

Why does FastAPI use `async def`? Why don't Python threads speed up heavy math? And when should you use **threads**, **`async/await`**, **multiprocessing**, or **Celery**?

This beginner-friendly guide answers all of those using simple analogies, diagrams, and a runnable Python benchmark!

---

## 1. Sync vs Concurrency vs Parallelism (Restaurant Analogy)

![Timeline comparing Synchronous execution, Concurrency with one waiter, and Parallelism with multiple chefs/CPU cores with LPM watermark]({{ '/assets/images/adv-concurrency-vs-parallelism.svg' | relative_url }})

*(Click any diagram to zoom full-screen.)*

* **Synchronous (Normal code):** Take Table 1's order → stand still staring at the kitchen until food is ready → then visit Table 2. Simple, slow for waiting!
* **Concurrency (`async/await` or `threading`):** **1 smart waiter** takes Table 1's order, sends it to the kitchen, and immediately serves Table 2 & 3 while Table 1's food cooks. Ideal for **I/O-bound** work (DB queries, HTTP calls, file reads).
* **Parallelism (`multiprocessing` / Celery workers):** **3 chefs cooking simultaneously** on 3 CPU cores. Ideal for **CPU-bound** work (image resizing, PDF generation, heavy calculations, ML).

---

## 2. Two Types of Work: I/O-Bound vs CPU-Bound

Always identify your bottleneck **before** picking a tool:

| Type | What the program spends time doing | Examples | Best Tool |
|:-----|:-----------------------------------|:---------|:----------|
| **I/O-Bound** | **Waiting** for outside systems | DB queries, API calls, reading files, sending email | **`async/await`** or **`threading`** |
| **CPU-Bound** | **Computing** inside the CPU | Video/image resize, PDF generation, heavy loops, encryption | **`multiprocessing`** or **Celery workers** |

---

## 3. `async` / `await` (`asyncio`)

`asyncio` uses **one thread** and switches between tasks *cooperatively* whenever code hits `await`:

```python
import asyncio


async def fetch_user(user_id: int) -> str:
    await asyncio.sleep(0.5)  # Simulates non-blocking DB/API wait
    return f"User {user_id}"


async def main() -> None:
    results = await asyncio.gather(
        fetch_user(1),
        fetch_user(2),
        fetch_user(3),
    )
    print(results)


if __name__ == "__main__":
    asyncio.run(main())
```

Output
{: .label .label-green }
```text
['User 1', 'User 2', 'User 3']
```

> **#1 FastAPI Rule:** **Never** put blocking code (`time.sleep()`, sync `requests.get()`) inside an `async def` route! It blocks the entire event loop so *every* user waits. Either use async libraries (`httpx.AsyncClient`) or define the route with normal `def` (FastAPI runs normal `def` routes in a thread pool automatically!).

---

## 4. Multithreading vs Multiprocessing

![Side-by-side diagram comparing Multithreading (single process, shared memory, one GIL) vs Multiprocessing (separate processes, isolated memory, multiple CPU cores) with LPM watermark]({{ '/assets/images/adv-multithreading-vs-multiprocessing.svg' | relative_url }})

### Multithreading (`threading` / `ThreadPoolExecutor`)
Multiple threads live inside **one Python process** and share the same memory:
* **Lightweight** & fast to start.
* **Great for blocking I/O libraries** (like sync `requests`, file operations, or legacy SDKs).
* **Race Condition tip:** Because threads share memory, two threads modifying the same variable at once can overwrite each other's update. Protect shared state with a **`threading.Lock()`**:

```python
import threading

counter = 0
lock = threading.Lock()


def add_many() -> None:
    global counter
    for _ in range(100_000):
        with lock:  # Only 1 thread updates counter at a time!
            counter += 1


threads = [threading.Thread(target=add_many) for _ in range(3)]
for t in threads:
    t.start()
for t in threads:
    t.join()

print("Final counter:", counter)  # Always 300000 safely!
```

Output
{: .label .label-green }
```text
Final counter: 300000
```

### Multiprocessing (`multiprocessing` / `ProcessPoolExecutor`)
Starts **separate Python processes**, each with its own memory and its own GIL — unlocking **all CPU cores** for true parallelism!
* **Best for** CPU-heavy tasks (image resizing, CSV crunching, math).
* Always guard the entry point with **`if __name__ == "__main__":`** (required on Windows & macOS!).

---

## 5. What is the Python GIL (Global Interpreter Lock)?

![Diagram explaining how the Python GIL forces CPU-bound threads to take turns, while I/O-bound threads release the GIL immediately while waiting, with LPM watermark]({{ '/assets/images/adv-python-gil.svg' | relative_url }})

Think of the **GIL** as a **single microphone** inside standard CPython:
* Only the thread holding the GIL can execute Python bytecode at that instant.
* On **CPU-bound tasks** (heavy math loops), Thread 1 and Thread 2 keep passing the microphone back and forth — so **threading does NOT make CPU math faster**!
* On **I/O-bound tasks** (waiting for PostgreSQL, HTTP, or disk), the waiting thread **drops the microphone**, so the other thread runs immediately — which is why **multithreading IS fast for I/O**!

> **Interview bonus note:** Standard CPython uses the GIL by default to keep memory management simple and safe. Python 3.13+ introduced an experimental free-threaded (*no-GIL*) build, so mention that *in standard CPython, use `multiprocessing` or worker processes for CPU-bound parallelism.*

---

## 6. Standalone Runnable Benchmark (`concurrency_demo.py`)

Run this locally to prove **both** halves of the GIL story on your own machine:

```python
import asyncio
import time
from concurrent.futures import ProcessPoolExecutor, ThreadPoolExecutor


def fake_io_task(task_id: int) -> str:
    time.sleep(0.5)
    return f"Task {task_id} done"


async def async_io_task(task_id: int) -> str:
    await asyncio.sleep(0.5)
    return f"Task {task_id} done"


def heavy_cpu_task(n: int) -> int:
    total = 0
    for i in range(n):
        total += i * i
    return total


async def main() -> None:
    print("=== I/O-Bound: 3 tasks x 0.5s wait ===")
    t0 = time.perf_counter()
    for i in range(1, 4):
        fake_io_task(i)
    print(f"Sync          : {time.perf_counter() - t0:.2f}s")

    t0 = time.perf_counter()
    with ThreadPoolExecutor(max_workers=3) as pool:
        list(pool.map(fake_io_task, [1, 2, 3]))
    print(f"Multithreading: {time.perf_counter() - t0:.2f}s")

    t0 = time.perf_counter()
    await asyncio.gather(async_io_task(1), async_io_task(2), async_io_task(3))
    print(f"Async/Await   : {time.perf_counter() - t0:.2f}s")

    print("\n=== CPU-Bound: 4 heavy math tasks ===")
    work = [8_000_000] * 4
    t0 = time.perf_counter()
    for w in work:
        heavy_cpu_task(w)
    print(f"Sync           : {time.perf_counter() - t0:.2f}s")

    t0 = time.perf_counter()
    with ThreadPoolExecutor(max_workers=4) as pool:
        list(pool.map(heavy_cpu_task, work))
    print(f"Multithreading : {time.perf_counter() - t0:.2f}s")

    t0 = time.perf_counter()
    with ProcessPoolExecutor(max_workers=4) as pool:
        list(pool.map(heavy_cpu_task, work))
    print(f"Multiprocessing: {time.perf_counter() - t0:.2f}s")


if __name__ == "__main__":
    asyncio.run(main())
```

### Run It Locally

```bash
python concurrency_demo.py
```

Output (sample run)
{: .label .label-green }
```text
=== I/O-Bound: 3 tasks x 0.5s wait ===
Sync          : 1.50s
Multithreading: 0.50s
Async/Await   : 0.51s

=== CPU-Bound: 4 heavy math tasks ===
Sync           : 2.06s
Multithreading : 2.01s
Multiprocessing: 1.20s
```

Look how clearly that matches the diagrams:
* On **I/O-bound** work: **both** Multithreading (`0.50s`) and `async/await` (`0.51s`) beat Sync (`1.50s`) by **3×**!
* On **CPU-bound** work: Multithreading (`2.01s`) is stuck with the GIL (same as Sync `2.06s`), while **Multiprocessing (`1.20s`)** runs across real CPU cores!

---

## 7. Quick Decision Cheat Sheet

| Approach | Memory | Best For | Common Backend Use |
|:---------|:-------|:---------|:-------------------|
| **Sync (`def`)** | Very low | Simple scripts, fast local logic | Small helpers, CLI scripts |
| **`async` / `await`** | Very low | High-concurrency **I/O-bound** | FastAPI routes, `httpx`, async DB |
| **Multithreading** | Low | Blocking **I/O-bound** libraries | Legacy SDKs, sync HTTP/file batches |
| **Multiprocessing** | Higher | **CPU-bound** work on 1 server | Batch image/video/math scripts |
| **Celery + Redis** | Separate worker | Long-running / retryable jobs | Emails, PDF reports, webhooks (see [Demo 3]({{ '/advanced-backend/celery-async-jobs/' | relative_url }})) |
