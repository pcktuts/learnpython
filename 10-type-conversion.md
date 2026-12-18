---
layout: page
title: Type Conversion
permalink: /type-conversion/
nav_order: 10
---
# Type Conversion
Type conversion is the process of converting the data type of a value such as integer, float, string etc. There are two types of type conversion in Python.

1. Implicit Type Conversion
1. Explicit Type Conversion

## Implicit Type Conversion
This is done by the Python intrepreter. In this example we take the difference of two variable which has different data types such as `int` and `float` but python automatically converted the result data type into `float` in order to prevent the data loss.

```python
num_int = 10
num_float = 2.5

difference = num_int - num_float
print(f"Value: {difference}, Type: {type(difference)}")
```

Output
{: .label .label-green }
```text
Value: 7.5, Type: <class 'float'>
```

## Explicit Type Conversion
Explicit type conversion is also known as type casting. We as a programmer do the type conversion here. We can use some of the inbuilt functions in python to do the explicit type conversion.

```python
num_str = "25"
num_int = int(num_str)
num_float = float(num_str)
pi = int(3.99)

print(num_int, type(num_int))
print(num_float, type(num_float))
print(pi, type(pi))
```

Output
{: .label .label-green }
```text
25 <class 'int'>
25.0 <class 'float'>
3 <class 'int'>
```

You cannot convert all the values from one data type to another. Look at the below code. This code throws a `run time error`, and we got a partial output only.

error
{: .label .label-red }
```python
print(int("123"))
print(int("hello"))
```

Output
{: .label .label-red }
```text
123
Traceback (most recent call last):
  File "main.py", line 2, in <module>
    print(int("hello"))
          ^^^^^^^^^^^^
ValueError: invalid literal for int() with base 10: 'hello'
```

## Points to note 
* Implicit conversion is done by Python interpreter only.
* Explicit type conversion is also known as type casting.
* In Explicit type conversion you may loose some data such as if you convert a `float` into `int` you will lose the fractional part.
