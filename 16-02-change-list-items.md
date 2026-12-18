---
layout: page
title: Change list items
permalink: /change-list-items/
nav_order: 2
parent: Lists
---
# Change List items
We can change list items in various ways

* Change a single item
* Change a range of items

## Change a single item
We can change a single item in the list using it's index position.

```python
fruits = ["apple", "banana", "cherry"]
fruits[1] = "blueberry"
print(fruits)
```

Output
{: .label .label-green }
```text
['apple', 'blueberry', 'cherry']
```

## Change a range of items
We can change a range of items in a list using slicing.

```python
fruits = ["apple", "banana", "cherry", "orange", "kiwi"]
fruits[1:3] = ["blueberry", "mango"]
print(fruits)
```

Output
{: .label .label-green }
```text
['apple', 'blueberry', 'mango', 'orange', 'kiwi']
```

## What will happen if number of items inserted is different from number of items replaced?

The length of the list will change.

```python
fruits = ["apple", "banana", "cherry"]
fruits[1:2] = ["blueberry", "mango", "kiwi"]
print(fruits)
print("Length:", len(fruits))
```

Output
{: .label .label-green }
```text
['apple', 'blueberry', 'mango', 'kiwi', 'cherry']
Length: 5
```