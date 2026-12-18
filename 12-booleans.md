---
layout: page
title: Booleans
permalink: /booleans/
nav_order: 12
---
# Booleans
The python data type `bool` is used to store two values i.e `True` or `False`.

Please note it is **`True`** not `true` similarly for false value it is **`False`** not `false` **not surronded** by quotes.

```python
is_active = True
is_logged_in = False

print(is_active, type(is_active))
print(is_logged_in, type(is_logged_in))
```

Output
{: .label .label-green }
```text
True <class 'bool'>
False <class 'bool'>
```

## When to use Booleans?
Booleans can be used when there is a need to compare two or more values.
When we compare two values it's output will be a `bool` value. When we compare two or more values these are called a boolean expression. We will learn about comparison operators in the later sessions but for now let's see some of them.

```python
print(10 > 5)
print(10 == 5)
print(10 < 5)
```

Output
{: .label .label-green }
```text
True
False
False
```

## Type casting values and variables to bool
We can use the inbuilt `bool()` function to evaluate any value to check whether it is `true` or `false`. **Most values are true**. Let's see the below example.

### Almost any value is `True` if it has some sort of content in it

```python
# Truthy values
print(bool("Hello"))
print(bool(15))
print(bool(["apple", "banana"]))

# Falsy values
print(bool(""))
print(bool(0))
print(bool([]))
print(bool(None))
```

Output
{: .label .label-green }
```text
True
True
True
False
False
False
False
```

### Booleans are the basis for the conditional `if else` statements in any programming language. We will learn about if else statements in upcoming sessions.