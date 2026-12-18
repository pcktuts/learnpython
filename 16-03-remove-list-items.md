---
layout: page
title: Remove list items
permalink: /remove-list-items/
nav_order: 3
parent: Lists
---
# Remove List items
We can remove list items in various ways.

* Remove an item by it's value
* Remove an item by it's index position

## Remove an item by it's value

```python
fruits = ["apple", "banana", "cherry"]
fruits.remove("banana")
print(fruits)
```

Output
{: .label .label-green }
```text
['apple', 'cherry']
```

### What happens if value is not in the list?
Python will throw an error.

error
{: .label .label-red }

```python
fruits = ["apple", "banana", "cherry"]
fruits.remove("mango")
```

Output
{: .label .label-red }
```text
Traceback (most recent call last):
  File "main.py", line 2, in <module>
    fruits.remove("mango")
ValueError: list.remove(x): x not in list
```


## Remove an item by it's index position

This can be done in two ways.
1. using inbuilt `pop()` method.
1. using `del` keyword.


## `pop()`
If the specified index doesn't exist `pop()` will throw an error.

```python
fruits = ["apple", "banana", "cherry"]
removed_item = fruits.pop(1)
print("Removed:", removed_item)
print("Remaining:", fruits)
```

Output
{: .label .label-green }
```text
Removed: banana
Remaining: ['apple', 'cherry']
```

If we do not provide an index position to `pop()`, It will remove the last item in the list.

```python
fruits = ["apple", "banana", "cherry"]
removed_item = fruits.pop()
print("Removed:", removed_item)
print("Remaining:", fruits)
```

Output
{: .label .label-green }
```text
Removed: cherry
Remaining: ['apple', 'banana']
```

## `del`

Using `del` we can either delete a single item in the list or we can delete the entire list from the memory.

### Delete a single item with `del`

```python
fruits = ["apple", "banana", "cherry"]
del fruits[0]
print(fruits)
```

Output
{: .label .label-green }
```text
['banana', 'cherry']
```

### Delete the entire list `del`

error
{: .label .label-red }

```python
fruits = ["apple", "banana", "cherry"]
del fruits
print(fruits)  # Raises NameError because fruits no longer exists
```

Output
{: .label .label-red }
```text
Traceback (most recent call last):
  File "main.py", line 3, in <module>
    print(fruits)  # Raises NameError because fruits no longer exists
          ^^^^^^
NameError: name 'fruits' is not defined
```