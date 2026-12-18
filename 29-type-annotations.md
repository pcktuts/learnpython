---
layout: page
title: Type Annotations
permalink: /type-annotations/
nav_order: 29
---

# Type Annotations

Python is a **dynamically typed** language, meaning you do not have to declare variable types before using them. However, **type annotations** (also called *type hints*) let you specify the expected data types for variables, function parameters, and return values.

## Why use Type Annotations?
* Makes code much easier to read and understand.
* Enables better autocomplete and error checking in editors like VS Code and PyCharm.
* Allows static type checkers (such as `mypy` or `pyright`) to catch bugs before running the program.

## Variable Type Annotations

You can annotate a variable using a colon `:` followed by the type.

```python
name: str = "Anu"
age: int = 22
score: float = 95.5
is_enrolled: bool = True

print(f"{name} ({age}) - Score: {score}, Enrolled: {is_enrolled}")
```

Output
{: .label .label-green }
```text
Anu (22) - Score: 95.5, Enrolled: True
```

## Function Parameter and Return Type Annotations

Use `:` for parameter types and `->` for the return type. Functions that do not return a value use `-> None`.

```python
def add_numbers(a: int, b: int) -> int:
    return a + b

def greet(name: str) -> None:
    print(f"Hello, {name}!")

total = add_numbers(10, 20)
print("Total:", total)
greet("Rahul")
```

Output
{: .label .label-green }
```text
Total: 30
Hello, Rahul!
```

## Annotating Collections (Python 3.9+)

In modern Python, you can use built-in types like `list`, `dict`, `tuple`, and `set` directly for type annotations without importing from `typing`.

```python
marks: list[int] = [85, 90, 78]
student: dict[str, str] = {"name": "Anu", "course": "Python"}
coordinates: tuple[int, int] = (10, 20)
unique_tags: set[str] = {"python", "beginner"}

print(marks)
print(student)
print(coordinates)
print(sorted(unique_tags))
```

Output
{: .label .label-green }
```text
[85, 90, 78]
{'name': 'Anu', 'course': 'Python'}
(10, 20)
['beginner', 'python']
```

## Union and Optional Types (`|` Syntax)

Use the `|` operator (Python 3.10+) when a value can be more than one type, or `| None` when a value is optional.

```python
def find_user(user_id: int | str) -> str | None:
    users: dict[str, str] = {"101": "Anu", "102": "Rahul"}
    return users.get(str(user_id))

print(find_user(101))
print(find_user("102"))
print(find_user(999))
```

Output
{: .label .label-green }
```text
Anu
Rahul
None
```

## Type Aliases with `type` (Python 3.12+)

In Python 3.12+, you can use the `type` keyword to give a readable name to complex types.

```python
type ScoreBoard = dict[str, list[int]]

scores: ScoreBoard = {
    "Anu": [88, 92, 95],
    "Rahul": [75, 80, 84],
}

for student, marks in scores.items():
    avg = sum(marks) / len(marks)
    print(f"{student}: {avg:.1f}")
```

Output
{: .label .label-green }
```text
Anu: 91.7
Rahul: 79.7
```

## Type Annotations in Classes

You can annotate class attributes, `__init__` parameters, and method return types.

```python
class Product:
    def __init__(self, title: str, price: float) -> None:
        self.title: str = title
        self.price: float = price

    def apply_discount(self, percent: float) -> float:
        return self.price * (1 - percent / 100)

laptop = Product("Laptop", 50000.0)
print(f"Discounted price: {laptop.apply_discount(10):.2f}")
```

Output
{: .label .label-green }
```text
Discounted price: 45000.00
```

## Important: Type Hints Are Not Enforced at Runtime

Python does **not** raise an error at runtime if a value does not match its annotation. Type annotations are stored in `__annotations__` for editors and static checkers.

```python
age: int = "twenty"  # Allowed at runtime, flagged by static type checkers
print(age, type(age))

def square(n: int) -> int:
    return n * n

print(square.__annotations__)
```

Output
{: .label .label-green }
```text
twenty <class 'str'>
{'n': <class 'int'>, 'return': <class 'int'>}
```
