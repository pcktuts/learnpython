---
layout: page
title: Decorators
permalink: /decorators/
nav_order: 1
parent: Advanced Python
---

# Decorators (`@decorator`)

A **decorator** is a function that **wraps another function** to add extra behavior (like logging, timing, or login checks) **without changing the original function's code**.

You'll see decorators *everywhere* in Python and FastAPI: `@property`, `@staticmethod`, `@dataclass`, and `@app.get("/users")`!

---

## 1. Quick Refresher: Functions Can Be Passed Around

In Python, functions are regular objects — you can pass a function into another function just like a variable:

```python
def shout(text: str) -> str:
    return text.upper()


def apply_func(func, message: str) -> str:
    return func(message)


print(apply_func(shout, "hello python"))
```

Output
{: .label .label-green }
```text
HELLO PYTHON
```

---

## 2. Your First Decorator

```python
def my_decorator(func):
    def wrapper():
        print("Before the function runs")
        func()
        print("After the function runs")
    return wrapper


@my_decorator
def say_hello():
    print("Hello!")


say_hello()
```

Output
{: .label .label-green }
```text
Before the function runs
Hello!
After the function runs
```

> `@my_decorator` above `def say_hello()` is simply shortcut syntax for:
> `say_hello = my_decorator(say_hello)`

---

## 3. Real-World Decorator (With Arguments & Return Values)

Real functions accept arguments and return values. Use `*args, **kwargs` inside `wrapper` and **`@functools.wraps(func)`** to keep the original function's name and docstring intact:

```python
import functools
import time


def timer(func):
    @functools.wraps(func)
    def wrapper(*args, **kwargs):
        start = time.perf_counter()
        result = func(*args, **kwargs)
        elapsed_ms = (time.perf_counter() - start) * 1000
        print(f"[{func.__name__}] finished in {elapsed_ms:.2f} ms")
        return result
    return wrapper


@timer
def calculate_squares(n: int) -> int:
    return sum(i * i for i in range(n))


total = calculate_squares(100_000)
print("Total:", total)
print("Function name:", calculate_squares.__name__)
```

Output (sample run)
{: .label .label-green }
```text
[calculate_squares] finished in 4.10 ms
Total: 333328333350000
Function name: calculate_squares
```

---

## 4. Simple Auth / Guard Example

```python
import functools


def require_login(func):
    @functools.wraps(func)
    def wrapper(user: dict, *args, **kwargs):
        if not user.get("logged_in"):
            print("Access denied! Please log in.")
            return None
        return func(user, *args, **kwargs)
    return wrapper


@require_login
def view_dashboard(user: dict) -> None:
    print(f"Welcome to your dashboard, {user['name']}!")


view_dashboard({"name": "Guest", "logged_in": False})
view_dashboard({"name": "Anu", "logged_in": True})
```

Output
{: .label .label-green }
```text
Access denied! Please log in.
Welcome to your dashboard, Anu!
```

---

## Where You'll Use Decorators Next
* **Python OOP:** `@property`, `@classmethod`, `@staticmethod`, `@dataclass`, `@abstractmethod`
* **FastAPI:** `@app.get("/jobs")`, `@app.post("/login")`
* **Testing (`pytest`):** `@pytest.fixture`, `@pytest.mark.parametrize`
