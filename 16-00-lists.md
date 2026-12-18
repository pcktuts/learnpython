---
layout: page
title: Lists
permalink: /lists/
nav_order: 16
has_children: true

---
# Lists 
So far we have learned about variable holding one value at a time. But this is not enough to solve real world problems. We can use lists to hold multiple values in it.


**A List stores a series of items in a particular order. You can access it's items using index, or using a loop.**

## Syntax

```python
x = [1, 2, 3]
```

## Creating a list

```python
fruits = ["apple", "banana", "cherry"]
print(fruits)
```

Output
{: .label .label-green }
```text
['apple', 'banana', 'cherry']
```

## Properties of a list

1. List items can be of any data type(string, integer, boolean etc)
1. List is a collection which is ordered
1. List items are changeable(mutable)
1. A single List can contain different types of data types(string, integer, boolean)
1. `type()` of list is `<class 'list'>`

## List items can be of any data type(string, integer, boolean etc)

```python
names = ["Alice", "Bob", "Charlie"]
numbers = [10, 20, 30, 40]
flags = [True, False, True]

print(names)
print(numbers)
print(flags)
```

Output
{: .label .label-green }
```text
['Alice', 'Bob', 'Charlie']
[10, 20, 30, 40]
[True, False, True]
```

## List is a collection which is ordered
Individual items in a list can be accessed with it's index.

```python
fruits = ["apple", "banana", "cherry"]
print(fruits[0])
print(fruits[1])
print(fruits[-1])
```

Output
{: .label .label-green }
```text
apple
banana
cherry
```

## List items are changeable(mutable)

We can change the individual items in a list with it's index.

```python
fruits = ["apple", "banana", "cherry"]
fruits[1] = "mango"
print(fruits)
```

Output
{: .label .label-green }
```text
['apple', 'mango', 'cherry']
```

## A single List can contain different types of data types(string, integer, boolean)

```python
mixed_list = ["Python", 3, True, 99.5]
print(mixed_list)
```

Output
{: .label .label-green }
```text
['Python', 3, True, 99.5]
```

## `type()` of list is `<class 'list'>`

```python
fruits = ["apple", "banana", "cherry"]
print(type(fruits))
```

Output
{: .label .label-green }
```text
<class 'list'>
```

## len() 
We can use the inbuilt `len()` method to find the number of items in a list.

```python
fruits = ["apple", "banana", "cherry"]
print(len(fruits))
```

Output
{: .label .label-green }
```text
3
```
