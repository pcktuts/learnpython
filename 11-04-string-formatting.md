---
layout: page
title: String formatting
permalink: /string-format/
nav_order: 4
parent: Strings

---
# String formatting

When you try to combine a `string` and a `number` it will result in an error as listed below.

error
{: .label .label-red }
```python
age = 25
message = "My age is " + age
print(message)
```

Output
{: .label .label-red }
```text
Traceback (most recent call last):
  File "main.py", line 2, in <module>
    message = "My age is " + age
              ~~~~~~~~~~~~~^~~~~
TypeError: can only concatenate str (not "int") to str
```

## Solution 1: use `Explicit` type casting to solve the problem.

```python
age = 25
message = "My age is " + str(age)
print(message)
```

Output
{: .label .label-green }
```text
My age is 25
```

## Solution 2: Combine strings and numbers by using the inbuilt `format()` method.

```python
name = "Alice"
age = 25
message = "My name is {} and I am {} years old.".format(name, age)
print(message)
```

Output
{: .label .label-green }
```text
My name is Alice and I am 25 years old.
```

## Solution 3: Use `f-strings` (Recommended in Python 3.12+)
Formatted string literals (`f-strings`) are the cleanest and fastest way to format strings in modern Python. Since Python 3.12, you can even reuse the same quote type inside `{}` expressions.

```python
name = "Alice"
age = 25
user = {"role": "developer"}

print(f"My name is {name} and I am {age} years old.")
print(f"Role: {user["role"]}")  # Reusing double quotes works in Python 3.12+
```

Output
{: .label .label-green }
```text
My name is Alice and I am 25 years old.
Role: developer
```

