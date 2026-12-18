---
layout: page
title: Polymorphism
permalink: /polymorphism/
nav_order: 3
parent: Object Oriented Programming
---

# Polymorphism

**Polymorphism** means *"many forms"*. In programming, it allows different classes to share the same method name, where each class implements its own specific behavior.

For example, `len()` works on strings, lists, and dictionaries, giving the length in a way appropriate for each type.

## Polymorphism Across Different Classes

```python
class Dog:
    def speak(self) -> str:
        return "Woof!"

class Cat:
    def speak(self) -> str:
        return "Meow!"

class Duck:
    def speak(self) -> str:
        return "Quack!"

animals = [Dog(), Cat(), Duck()]
for animal in animals:
    print(animal.speak())
```

Output
{: .label .label-green }
```text
Woof!
Meow!
Quack!
```

## Method Overriding in Inheritance

When a child class defines a method with the same name as one in its parent class, the child's method **overrides** the parent's version.

```python
class Vehicle:
    def __init__(self, brand: str) -> None:
        self.brand = brand

    def start(self) -> None:
        print(f"{self.brand} vehicle is starting...")

class ElectricCar(Vehicle):
    def start(self) -> None:
        print(f"{self.brand} electric car powers on silently!")

class Bike(Vehicle):
    def start(self) -> None:
        print(f"{self.brand} bike kick-starts!")

vehicles: list[Vehicle] = [ElectricCar("Tata"), Bike("Yamaha")]
for v in vehicles:
    v.start()
```

Output
{: .label .label-green }
```text
Tata electric car powers on silently!
Yamaha bike kick-starts!
```

## Extending the Parent Method with `super()`

A child class can override a method while still reusing the parent's behavior using `super()`.

```python
class Employee:
    def __init__(self, name: str, salary: float) -> None:
        self.name = name
        self.salary = salary

    def total_pay(self) -> float:
        return self.salary

class Manager(Employee):
    def __init__(self, name: str, salary: float, bonus: float) -> None:
        super().__init__(name, salary)
        self.bonus = bonus

    def total_pay(self) -> float:
        return super().total_pay() + self.bonus

dev = Employee("Anu", 50000)
mgr = Manager("Meera", 70000, 15000)

print(f"{dev.name}: {dev.total_pay()}")
print(f"{mgr.name}: {mgr.total_pay()}")
```

Output
{: .label .label-green }
```text
Anu: 50000
Meera: 85000
```
