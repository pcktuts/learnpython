---
layout: page
title: Inheritance 
permalink: /inheritance/
nav_order: 1
parent: Object Oriented Programming



---

# Inheritance 
Inheritance allows us to create a class which can inherits all the methods and properties of another class. Thus it enables code reusability. 

* Parent Class - Class from which another class is inheriting
* Child Class - Class which inherits from the Parent class, it is also called derived class.

```python
class Person:
    def __init__(self, first_name, last_name):
        self.first_name = first_name
        self.last_name = last_name

    def print_name(self):
        print(f"{self.first_name} {self.last_name}")

class Student(Person):
    pass

student = Student("Anu", "Menon")
student.print_name()
```

Output
{: .label .label-green }
```text
Anu Menon
```

## Using `__init__` in the child class

We can pass params to the parent class constructor also we can use any extra arguments which we need in the child class as well. In this way we can extend the child class by using parent class features and adding it's own unique features as well.

```python
class Person:
    def __init__(self, first_name, last_name):
        self.first_name = first_name
        self.last_name = last_name

    def print_name(self):
        print(f"{self.first_name} {self.last_name}")

class Student(Person):
    def __init__(self, first_name, last_name, graduation_year):
        super().__init__(first_name, last_name)
        self.graduation_year = graduation_year

    def welcome(self):
        print(f"Welcome {self.first_name} {self.last_name}, Class of {self.graduation_year}")

student = Student("Rahul", "Nair", 2026)
student.print_name()
student.welcome()
```

Output
{: .label .label-green }
```text
Rahul Nair
Welcome Rahul Nair, Class of 2026
```





