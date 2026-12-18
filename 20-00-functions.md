---
layout: page
title: Functions
permalink: /functions/
nav_order: 20
has_children: true


---
# Functions
So far we have used code which is executed when we run a program and used some of the inbuilt Python functions.

**Functions are block of code which are executed only when it is called.**
## Properties of functions
* Every function has a unique name
* We can pass optional parameters(inputs) to a function
* Functions can `return` a data which can be used in the program

Functions can be created with the keyword `def`. Let's see a sample function below.

```python
def greet():
    print("Hello from a function!")

greet()
```

Output
{: .label .label-green }
```text
Hello from a function!
```


## Arguments or function params or just `args` in Python docs
The inputs that we pass to a function are generally called arguments. Arguments are optional. You can pass multiple arguments to a function. Let's see an example function which accepts some arguments.

```python
def greet_user(first_name, last_name):
    print(f"Hello, {first_name} {last_name}!")

greet_user("Anu", "Menon")
greet_user("Rahul", "Nair")
```

Output
{: .label .label-green }
```text
Hello, Anu Menon!
Hello, Rahul Nair!
```


## Arbitrary Arguments, *args

If you add a `*` before the argument name in a function you can pass any number of arguments to that function which can be accessed with it's index.

```python
def list_students(*names):
    print("First student:", names[0])
    print("All students:", names)

list_students("Anu", "Rahul", "Meera")
```

Output
{: .label .label-green }
```text
First student: Anu
All students: ('Anu', 'Rahul', 'Meera')
```

## Keyword Arguments 
We can also pass named params to a function like `key = value`

```python
def describe_pet(animal, name):
    print(f"I have a {animal} named {name}.")

describe_pet(name="Bruno", animal="dog")
```

Output
{: .label .label-green }
```text
I have a dog named Bruno.
```

## Arbitrary Keyword Arguments, **kwargs

If you use double asterik `**` in a function param, you can pass any number of keyword arguments to a function.

```python
def print_profile(**user):
    print("Name:", user["name"])
    print("Details:", user)

print_profile(name="Anu", age=22, city="Kochi")
```

Output
{: .label .label-green }
```text
Name: Anu
Details: {'name': 'Anu', 'age': 22, 'city': 'Kochi'}
```

## Default Parameter Value

We can set a default value for a function param. If we do not pass the value while we call that function, then the default value will be called.

```python
def greet_country(country="India"):
    print(f"I am from {country}")

greet_country("Japan")
greet_country()
```

Output
{: .label .label-green }
```text
I am from Japan
I am from India
```

## Function returning a value
We can use function to return a value using the `return` keyword. The returned data can be used later in the program. Returned value is not printed unless you print it.

```python
def add_numbers(a, b):
    return a + b

total = add_numbers(10, 20)
print("Sum:", total)
```

Output
{: .label .label-green }
```text
Sum: 30
```

## pass in functions

We can also use `pass` keyword in functions which can skip the function definition.

```python
def future_feature():
    pass

print("Program continues without error")
```

Output
{: .label .label-green }
```text
Program continues without error
```






















