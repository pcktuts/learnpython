---
layout: page
title: Tuples
permalink: /tuples/
nav_order: 21


---
# Tuples
Tuples are collections which are ordered and **immutable**. For tuples we use round `()` brackets.

## Syntax

```python
my_tuple = (1, 2, 3)
```
## Properties of Tuples
* Ordered, elements can be accessed using index.
* Allows duplicate elements.
* Tuples are immutable, once defined it cannot be changed.
* Type of tuple is `<class 'tuple'>` 

## Creating tuple with one item
If there is only one item in tuple we have to add a `,` after the first element otherwise it is treated as a string.

```python
single_tuple = ("apple",)
not_a_tuple = ("apple")

print(type(single_tuple))
print(type(not_a_tuple))
```

Output
{: .label .label-green }
```text
<class 'tuple'>
<class 'str'>
```

## Change tuple values

You cannot directly change tuples values. Let's see what will happen if we try that.

error
{: .label .label-red }

```python
fruits = ("apple", "banana", "cherry")
fruits[1] = "mango"
```

Output
{: .label .label-red }
```text
Traceback (most recent call last):
  File "main.py", line 2, in <module>
    fruits[1] = "mango"
    ~~~~~~^^^
TypeError: 'tuple' object does not support item assignment
```

## Workaround for changing a tuple value

Convert the tuple into a list then append values then convert it back to a tuple again.

```python
fruits = ("apple", "banana", "cherry")
temp_list = list(fruits)
temp_list.append("mango")
fruits = tuple(temp_list)

print(fruits)
```

Output
{: .label .label-green }
```text
('apple', 'banana', 'cherry', 'mango')
```

## Accessing tuple items
We can access individual elements using it's index value and use for loop to print all the items.

```python
fruits = ("apple", "banana", "cherry")
print("First item:", fruits[0])
print("Last item:", fruits[-1])

for fruit in fruits:
    print(fruit)
```

Output
{: .label .label-green }
```text
First item: apple
Last item: cherry
apple
banana
cherry
```
