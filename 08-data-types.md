---
layout: page
title: Data Types
permalink: /data-types/
nav_order: 8
---
# Data Types
Consider the following example
```python
age = 20 # data type is integer
name = "Muhammed" # data type is string
score = 95.6 # data type is floating point number
```
Data type means the type of the value that a variable holds. In the above example variable `age` has a value of `20` and the data type of `age` is `integer`. The data type is automatically set when you declare a variable. We can set the data type as well.

Below listed are the data types in Python. Makred in **bold** are the ones that we use most of the time. We will learn about the important data types in upcoming session.

| Category     | Data type       
|:-------------|:------------------
| Text Type    | **str** 
| Numeric Types| **int, float**, complex 
| Boolean Type | **bool**    
| Sequence Types | **list, tuple, range**
| Mapping Type | **dict**
| Set Types    | set, frozenset
| Binary Types | bytes, bytearray, memoryview

To know the type of a variable you can use python's inbuilt function like this.

```python
age = 20
name = "Muhammed"
score = 95.6
is_active = True

print(type(age))
print(type(name))
print(type(score))
print(type(is_active))
```

Output
{: .label .label-green }
```text
<class 'int'>
<class 'str'>
<class 'float'>
<class 'bool'>
```