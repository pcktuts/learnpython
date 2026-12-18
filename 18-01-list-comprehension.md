---
layout: page
title: List Comprehension
permalink: /list-comprehension/
nav_order: 1
parent: More about Lists

---
# List Comprehension

We can use List comprehension to create a new list from an existing list based upon some condition with a shorter one line syntax. Let's try to understand with an example.

## Example problem : Select even numbers in a list?

### Using normal for loops

```python
numbers = [1, 2, 3, 4, 5, 6, 7, 8]
even_numbers = []

for num in numbers:
    if num % 2 == 0:
        even_numbers.append(num)

print(even_numbers)
```

Output
{: .label .label-green }
```text
[2, 4, 6, 8]
```

### Using List Comprehension

The syntax
```python
newlist = [expression for item in iterable if condition == True]
```

```python
numbers = [1, 2, 3, 4, 5, 6, 7, 8]
even_numbers = [num for num in numbers if num % 2 == 0]
print("Even numbers:", even_numbers)
print("Original:", numbers)
```

Output
{: .label .label-green }
```text
Even numbers: [2, 4, 6, 8]
Original: [1, 2, 3, 4, 5, 6, 7, 8]
```
The original lists remain unchanged, only the new list get updated.

## Let's see one more example
Find items in a list which contains character `a` in it

```python
fruits = ["apple", "banana", "cherry", "kiwi", "mango"]
fruits_with_a = [fruit for fruit in fruits if "a" in fruit]
print(fruits_with_a)
```

Output
{: .label .label-green }
```text
['apple', 'banana', 'mango']
```

## Expression
The `expression` is the current item in the iteration, which we can manupulate and it will change the final output of the list.

## Example

Here the expression part is manipulated as `x.upper()` so each item in the list will be in uppercase.

```python
fruits = ["apple", "banana", "cherry"]
upper_fruits = [x.upper() for x in fruits]
print(upper_fruits)
```

Output
{: .label .label-green }
```text
['APPLE', 'BANANA', 'CHERRY']
```

We can also use `if else` conditions in list comprehension

## Example : Hide the odd numbers in the list

```python
numbers = [1, 2, 3, 4, 5, 6]
result = [num if num % 2 == 0 else "*" for num in numbers]
print(result)
```

Output
{: .label .label-green }
```text
['*', 2, '*', 4, '*', 6]
```
