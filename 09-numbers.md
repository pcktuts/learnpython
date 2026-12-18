---
layout: page
title: Numbers
permalink: /numbers/
nav_order: 9
---
# Numbers

There are three numeric data types in python as listed below. Out of which we will discuss commonly used first two data types here.

* **int**
* **float**
* complex

Some valid integers and floating point variables

```python
count = 10
temperature = -5
price = 99.95
balance = -12.5

print(count, type(count))
print(temperature, type(temperature))
print(price, type(price))
print(balance, type(balance))
```

Output
{: .label .label-green }
```text
10 <class 'int'>
-5 <class 'int'>
99.95 <class 'float'>
-12.5 <class 'float'>
```

If you add quotes either single or double. It will not be numeric data type even though they are numbers. Let's prove it by checking the type of that.

```python
num_str = "25"
float_str = '3.14'

print(num_str, type(num_str))
print(float_str, type(float_str))
```

Output
{: .label .label-green }
```text
25 <class 'str'>
3.14 <class 'str'>
```

You can give both positive and negative numbers in Python.

Type conversion 

```python
x = 10     # int
y = 2.8    # float

a = float(x)  # convert int to float
b = int(y)    # convert float to int (truncates decimal part)

print(a, type(a))
print(b, type(b))
```

Output
{: .label .label-green }
```text
10.0 <class 'float'>
2 <class 'int'>
```