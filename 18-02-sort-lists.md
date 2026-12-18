---
layout: page
title: Sorting Lists
permalink: /sorting-lists/
nav_order: 2
parent: More about Lists

---
# Sorting List
A list can be sorted in several ways as listed below.
* Alphabetical sorting (Ascending & Descending) 
* Numerical sorting (Ascending & Descending) 
* Custom sorting using a function

## Alphabetic sorting

```python
fruits = ["orange", "mango", "kiwi", "apple", "banana"]
fruits.sort()
print("Ascending:", fruits)

fruits.sort(reverse=True)
print("Descending:", fruits)
```

Output
{: .label .label-green }
```text
Ascending: ['apple', 'banana', 'kiwi', 'mango', 'orange']
Descending: ['orange', 'mango', 'kiwi', 'banana', 'apple']
```

## Numerical sorting

```python
numbers = [100, 50, 65, 82, 23]
numbers.sort()
print("Ascending:", numbers)

numbers.sort(reverse=True)
print("Descending:", numbers)
```

Output
{: .label .label-green }
```text
Ascending: [23, 50, 65, 82, 100]
Descending: [100, 82, 65, 50, 23]
```

## Custom sorting using a function

You need to understand what is a function before we can learn this, which we will cover in later sessions. Make sure you understand what is a function before reading this. 

```python
def distance_from_50(n):
    return abs(n - 50)

numbers = [100, 50, 65, 82, 23]
numbers.sort(key=distance_from_50)
print(numbers)
```

Output
{: .label .label-green }
```text
[50, 65, 23, 82, 100]
```
