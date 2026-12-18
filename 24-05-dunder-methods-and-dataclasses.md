---
layout: page
title: Dunder Methods & Dataclasses
permalink: /dunder-methods-and-dataclasses/
nav_order: 5
parent: Object Oriented Programming
---

# Dunder Methods & Dataclasses

**Dunder methods** (short for *"double underscore"* methods, such as `__init__`, `__str__`, and `__len__`) let your custom classes work seamlessly with built-in Python functions like `print()`, `len()`, and `==`.

## Without `__str__`

By default, printing a custom object shows its class name and memory address, which is not very helpful.

```python
class Book:
    def __init__(self, title: str, author: str) -> None:
        self.title = title
        self.author = author

book = Book("Python Basics", "Anu")
print(book)
```

Example Output
{: .label .label-green }
```text
<__main__.Book object at 0x7f8b2c1d4190>
```

## Common Dunder Methods (`__str__`, `__len__`, `__eq__`)

* `__str__(self)` — controls what `print(obj)` and `str(obj)` display.
* `__len__(self)` — controls what `len(obj)` returns.
* `__eq__(self, other)` — controls how `obj1 == obj2` compares two objects.

```python
class Book:
    def __init__(self, title: str, pages: int) -> None:
        self.title = title
        self.pages = pages

    def __str__(self) -> str:
        return f"'{self.title}' ({self.pages} pages)"

    def __len__(self) -> int:
        return self.pages

    def __eq__(self, other: object) -> bool:
        if not isinstance(other, Book):
            return NotImplemented
        return self.title == other.title and self.pages == other.pages

b1 = Book("Python Basics", 220)
b2 = Book("Python Basics", 220)

print(b1)
print("Pages:", len(b1))
print("Same book?", b1 == b2)
```

Output
{: .label .label-green }
```text
'Python Basics' (220 pages)
Pages: 220
Same book? True
```

## Dataclasses (Modern Python)

When a class mainly stores data, writing `__init__`, `__repr__`, and `__eq__` manually becomes repetitive. Python's `@dataclass` decorator (with type annotations) generates all three automatically!

```python
from dataclasses import dataclass

@dataclass
class Product:
    name: str
    price: float
    in_stock: bool = True

p1 = Product("Keyboard", 1499.0)
p2 = Product("Keyboard", 1499.0)
p3 = Product("Mouse", 799.0, in_stock=False)

print(p1)
print(p3)
print("Equal?", p1 == p2)
```

Output
{: .label .label-green }
```text
Product(name='Keyboard', price=1499.0, in_stock=True)
Product(name='Mouse', price=799.0, in_stock=False)
Equal? True
```
