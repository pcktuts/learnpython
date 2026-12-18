---
layout: page
title: Abstraction
permalink: /abstraction/
nav_order: 6
parent: Object Oriented Programming
---

# Abstraction

**Abstraction** means hiding complex internal details and showing only the essential features or actions an object should support.

In Python, you can define an **Abstract Base Class (ABC)** using the inbuilt `abc` module. An abstract class acts as a strict blueprint: it declares methods that every child class **must** implement.

## Defining an Abstract Class

* Inherit from `ABC`.
* Mark required methods with `@abstractmethod`.
* You **cannot** create an object directly from an abstract class.

```python
from abc import ABC, abstractmethod
import math

class Shape(ABC):
    @abstractmethod
    def area(self) -> float:
        pass

class Rectangle(Shape):
    def __init__(self, width: float, height: float) -> None:
        self.width = width
        self.height = height

    def area(self) -> float:
        return self.width * self.height

class Circle(Shape):
    def __init__(self, radius: float) -> None:
        self.radius = radius

    def area(self) -> float:
        return math.pi * self.radius ** 2

shapes: list[Shape] = [Rectangle(4, 5), Circle(3)]
for shape in shapes:
    print(f"{shape.__class__.__name__} area: {shape.area():.2f}")
```

Output
{: .label .label-green }
```text
Rectangle area: 20.00
Circle area: 28.27
```

## What happens if you try to instantiate an Abstract Class?

Python raises a `TypeError` if you try to instantiate `Shape()` directly, or if a child class forgets to implement `@abstractmethod`.

error
{: .label .label-red }
```python
from abc import ABC, abstractmethod

class Shape(ABC):
    @abstractmethod
    def area(self) -> float:
        pass

shape = Shape()
```

Output
{: .label .label-red }
```text
Traceback (most recent call last):
  File "main.py", line 7, in <module>
    shape = Shape()
            ^^^^^^^
TypeError: Can't instantiate abstract class Shape without an implementation for abstract method 'area'
```

## The 4 Pillars of OOP at a Glance

| Pillar | Purpose | Python Tool |
|:-------|:--------|:------------|
| **Encapsulation** | Protect & validate internal data | `_attr`, `__attr`, `@property` |
| **Inheritance** | Reuse code from a parent class | `class Child(Parent):`, `super()` |
| **Polymorphism** | Share a method name with different behaviors | Method overriding, duck typing |
| **Abstraction** | Enforce a blueprint/contract | `abc.ABC`, `@abstractmethod` |
