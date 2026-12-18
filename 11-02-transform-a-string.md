---
layout: page
title: Transforming Strings
permalink: /transforming-strings/
nav_order: 2
parent: Strings

---
# Transforming Strings
We can transform strings using the inbuilt functions in python. Some of the commonly used string functions are listed below.

```python
message = "  Learn Python  "
print(message.upper())
print(message.lower())
print(message.strip())
print(message.replace("Python", "Programming"))
print(message.split())
```

Output
{: .label .label-green }
```text
  LEARN PYTHON  
  learn python  
Learn Python
  Learn Programming  
['Learn', 'Python']
```

In Python strings are **immutable** means once you define it you cannot change it. If you try to change it directly it will result in an error.

error
{: .label .label-red }
```python
name = "Python"
name[0] = "J"
```

Output
{: .label .label-red }
```text
Traceback (most recent call last):
  File "main.py", line 2, in <module>
    name[0] = "J"
    ~~~~^^^
TypeError: 'str' object does not support item assignment
```

One possible solution is to create new variable and change it something like this

```python
name = "Python"
new_name = "J" + name[1:]
print(new_name)
```

Output
{: .label .label-green }
```text
Jython
```

## If strings are immutable how python's inbuilt functions are able to change it?
Let's dig deeper and understand it. Any variable that you create in Python has a **`unique id`**. We can use the inbuilt method called **`id()`** to find it's id. It is the memory memory address of that variable.

```python
text = "python"
print(id(text))

upper_text = text.upper()
print(upper_text)
print(id(upper_text))  # Different id: a new string object is created
```

Output
{: .label .label-green }
```text
140234567890128
PYTHON
140234567912352
```



## Why strings are immutable in Python?
In Python, strings are made immutable so that programmers cannot alter the contents of it accidently. This will helps to write cleaner code with lesser bugs.
