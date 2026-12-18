---
layout: page
title: Lambda 
permalink: /lambda/
nav_order: 23


---
# Lambda 
A lambda is small anonymous function. It can take multiple arguments but can have only one expression.

## Syntax

```python
lambda arguments : expression
```
```python
add = lambda a, b: a + b
print(add(5, 3))

square = lambda x: x * x
print(square(4))
```

Output
{: .label .label-green }
```text
8
16
```

The normal functions can return a lambda expression. Which can be executed later when we execute the lambda expression.

```python
def make_multiplier(n):
    return lambda x: x * n

doubler = make_multiplier(2)
tripler = make_multiplier(3)

print(doubler(10))
print(tripler(10))
```

Output
{: .label .label-green }
```text
20
30
```