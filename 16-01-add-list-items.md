---
layout: page
title: Adding items to List
permalink: /add-list-items/
nav_order: 1
parent: Lists
---
# Adding items to List 
We can add items to a list in various ways as listed below.

* Insert Items - Insert items to a particular position
* Append Items - Adding items to the end of a list
* Extend List - Adding items to a list from another list

## Insert Items 
Insert items to a particular position in the list.

### Method to use: `insert()`

```python
fruits = ["apple", "banana", "cherry"]
fruits.insert(1, "orange")
print(fruits)
```

Output
{: .label .label-green }
```text
['apple', 'orange', 'banana', 'cherry']
```

## Append Items 
Append means adding items to the end of a list.

### Method to use: `append()`

```python
fruits = ["apple", "banana", "cherry"]
fruits.append("mango")
print(fruits)
```

Output
{: .label .label-green }
```text
['apple', 'banana', 'cherry', 'mango']
```

## Extend List 
Extending means we can add items to a list from another list. In this way we can add more than one items at once.

### Method to use: `extend()`

```python
fruits = ["apple", "banana"]
more_fruits = ["cherry", "mango"]
fruits.extend(more_fruits)
print(fruits)
```

Output
{: .label .label-green }
```text
['apple', 'banana', 'cherry', 'mango']
```

## Join Two Lists
we can use the `+` operator to join two lists.

```python
list1 = ["a", "b", "c"]
list2 = [1, 2, 3]
joined = list1 + list2
print(joined)
```

Output
{: .label .label-green }
```text
['a', 'b', 'c', 1, 2, 3]
```