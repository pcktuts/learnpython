---
layout: page
title: Class and Static Methods
permalink: /class-and-static-methods/
nav_order: 4
parent: Object Oriented Programming
---

# Class Attributes, Class Methods, and Static Methods

Inside a Python class, data and methods can belong either to an individual **instance (object)** or to the **class** itself.

## Instance Attributes vs Class Attributes

* **Instance attributes** are defined inside `__init__` using `self` and belong to each individual object.
* **Class attributes** are defined directly inside the class body and are shared across all instances of that class.

```python
class Student:
    school_name = "LPM Academy"  # Class attribute (shared)

    def __init__(self, name: str) -> None:
        self.name = name  # Instance attribute (unique per object)

s1 = Student("Anu")
s2 = Student("Rahul")

print(s1.name, "-", s1.school_name)
print(s2.name, "-", s2.school_name)
```

Output
{: .label .label-green }
```text
Anu - LPM Academy
Rahul - LPM Academy
```

## Types of Methods in a Class

| Method Type | Decorator | First Parameter | Can Access |
|:------------|:----------|:----------------|:-----------|
| **Instance Method** | *(none)* | `self` | Instance & class attributes |
| **Class Method** | `@classmethod` | `cls` | Class attributes; great for alternative constructors |
| **Static Method** | `@staticmethod` | *(none)* | Only passed arguments (utility helper) |

## `@classmethod` (Alternative Constructors)

A `@classmethod` receives the class `cls` instead of `self`. It is commonly used to create objects from different input formats (like strings or dictionaries).

```python
from typing import Self

class User:
    total_users = 0

    def __init__(self, name: str, age: int) -> None:
        self.name = name
        self.age = age
        User.total_users += 1

    @classmethod
    def from_string(cls, user_str: str) -> Self:
        name, age_str = user_str.split(",")
        return cls(name.strip(), int(age_str.strip()))

u1 = User("Anu", 22)
u2 = User.from_string("Rahul, 24")

print(u2.name, u2.age)
print("Total users:", User.total_users)
```

Output
{: .label .label-green }
```text
Rahul 24
Total users: 2
```

## `@staticmethod` (Utility Functions Inside a Class)

A `@staticmethod` does not need `self` or `cls`. Use it for helper logic that is related to the class but does not depend on any object or class state.

```python
class MathHelper:
    @staticmethod
    def is_even(number: int) -> bool:
        return number % 2 == 0

print(MathHelper.is_even(10))
print(MathHelper.is_even(7))
```

Output
{: .label .label-green }
```text
True
False
```
