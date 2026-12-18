---
layout: page
title: Break, Continue
permalink: /break-continue/
nav_order: 1
parent: Loops

---
# Break, Continue

## Break statement
`break` statement is used to exit from a loop before it has finished it's iteration. It can be used with both `while` loop and `for` loop.

```python
fruits = ["apple", "banana", "cherry", "mango"]
for fruit in fruits:
    if fruit == "cherry":
        break
    print(fruit)
```

Output
{: .label .label-green }
```text
apple
banana
```

## Continue statement
`continue` statement is used to stop the current iteration of a loop. It can be used with both `while` loop and `for` loop.

```python
fruits = ["apple", "banana", "cherry", "mango"]
for fruit in fruits:
    if fruit == "banana":
        continue
    print(fruit)
```

Output
{: .label .label-green }
```text
apple
cherry
mango
```