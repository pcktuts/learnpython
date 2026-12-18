---
layout: page
title: Loops
permalink: /loops/
nav_order: 17
has_children: true

---
# Loops 

In computer science, a loop is a programming structure that repeats a sequence of instructions until a specific condition is met.

## In Python we have 2 kind of loops
1. `while` loop
1. `for` loop

## While loop

A `while` loop is executed as long as a condition is `True`.

### Syntax

```python
while(boolean condition):
    # statements to be executed if condition is true
```
```python
count = 1
while count <= 5:
    print(count)
    count += 1
```

Output
{: .label .label-green }
```text
1
2
3
4
5
```


## for loop

We can use `for` loop to iterate over a sequence of items such as (strings, lists, tuples, dict etc).

```python
fruits = ["apple", "banana", "cherry"]
for fruit in fruits:
    print(fruit)
```

Output
{: .label .label-green }
```text
apple
banana
cherry
```

### We can Loop over strings like this

```python
for char in "Python":
    print(char)
```

Output
{: .label .label-green }
```text
P
y
t
h
o
n
```

## range() Function

We can use the this inbuilt `range()` function to loop through a block of code specified number of times. It has 3 parameters using that we can customise the output. All the parameters are integers.

### Syntax

```python
for x in range(start, stop, step):
    print(x)
```

```python
for num in range(2, 10, 2):
    print(num)
```

Output
{: .label .label-green }
```text
2
4
6
8
```