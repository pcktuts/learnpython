---
layout: page
title: Modules 
permalink: /modules/
nav_order: 27



---
# Modules

As our application grows we need to split code into different files so that it is easier to manage the code and reuse the code. We can include or add code in one file to another using the module concept. There are two kind of modules available, one is user defined modules and other is Python's inbuilt modules.

Create a module file `mymodule.py`:

```python
# mymodule.py
def greet(name):
    print(f"Hello, {name}!")

course = "Python 3.13"
```

Use it in `main.py` (in the same folder):

```python
# main.py
import mymodule

mymodule.greet("Anu")
print(mymodule.course)
```

Output
{: .label .label-green }
```text
Hello, Anu!
Python 3.13
```

## Module aliasing with `as`
We can use aliasing or another name for a module while we import it.

```python
# main.py
import mymodule as mm

mm.greet("Rahul")
```

Output
{: .label .label-green }
```text
Hello, Rahul!
```

## Inbuilt modules

Python provides lot of inbuilt modules for some of the common tasks which are required in our application. Here we lists some of them, there are many more.

```python
import math
import datetime
import platform

print("Square root of 25:", math.sqrt(25))
print("Pi:", round(math.pi, 4))
print("Today:", datetime.date.today())
print("Python version:", platform.python_version())
```

Example Output
{: .label .label-green }
```text
Square root of 25: 5.0
Pi: 3.1416
Today: 2026-12-18
Python version: 3.13.2
```