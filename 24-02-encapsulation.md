---
layout: page
title: Encapsulation
permalink: /encapsulation/
nav_order: 2
parent: Object Oriented Programming
---

# Encapsulation

**Encapsulation** means bundling data (attributes) and the methods that operate on that data inside a single class, and restricting direct accidental modification of internal data.

Think of a bank account: you should not be able to set your balance to `-5000` directly. Instead, deposits and withdrawals go through methods that validate the amount.

## Access Conventions in Python

Python uses naming conventions to indicate how attributes should be accessed:

| Naming Style | Meaning | Example |
|:-------------|:--------|:--------|
| `name` | **Public** — accessible anywhere | `self.owner` |
| `_name` | **Protected** — internal use convention (still accessible, signals "do not touch directly") | `self._pin` |
| `__name` | **Private (Name Mangling)** — Python renames it internally to `_ClassName__name` to prevent accidental access | `self.__balance` |

## Example: Protecting Data with Private Attributes

```python
class BankAccount:
    def __init__(self, owner: str, balance: float) -> None:
        self.owner = owner
        self.__balance = balance  # Private attribute

    def deposit(self, amount: float) -> None:
        if amount > 0:
            self.__balance += amount
        else:
            print("Deposit amount must be positive")

    def get_balance(self) -> float:
        return self.__balance

account = BankAccount("Anu", 1000.0)
account.deposit(500.0)
print("Owner:", account.owner)
print("Balance:", account.get_balance())
```

Output
{: .label .label-green }
```text
Owner: Anu
Balance: 1500.0
```

Trying to access `account.__balance` directly outside the class raises an `AttributeError`:

error
{: .label .label-red }
```python
class BankAccount:
    def __init__(self, balance: float) -> None:
        self.__balance = balance

account = BankAccount(1000.0)
print(account.__balance)
```

Output
{: .label .label-red }
```text
Traceback (most recent call last):
  File "main.py", line 6, in <module>
    print(account.__balance)
          ^^^^^^^^^^^^^^^^^
AttributeError: 'BankAccount' object has no attribute '__balance'
```

## Using `@property` (The Pythonic Way)

Instead of writing manual `get_` and `set_` methods, Python provides the `@property` decorator so you can read and validate attributes naturally like regular fields.

```python
class Student:
    def __init__(self, name: str, marks: int) -> None:
        self.name = name
        self._marks = 0
        self.marks = marks  # Calls the setter for validation

    @property
    def marks(self) -> int:
        return self._marks

    @marks.setter
    def marks(self, value: int) -> None:
        if 0 <= value <= 100:
            self._marks = value
        else:
            raise ValueError("Marks must be between 0 and 100")

student = Student("Rahul", 88)
print(student.marks)

student.marks = 95
print(student.marks)
```

Output
{: .label .label-green }
```text
88
95
```
