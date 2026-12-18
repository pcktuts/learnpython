---
layout: page
title: Recursion 
permalink: /recursion/
nav_order: 1
parent: Functions

---
# Recursion
A function which calls itself is called as recursion or recursive function. It is an important concept in software engineering. Some problems can be solved using recursion only.

**A recursive function must have some exit condition**

```python
def factorial(n):
    if n <= 1:  # Base case (exit condition)
        return 1
    return n * factorial(n - 1)

print("Factorial of 5:", factorial(5))
```

Output
{: .label .label-green }
```text
Factorial of 5: 120
```

A Real world example

<a href="https://stackoverflow.com/questions/62489105/php-tree-get-list-of-all-parents-of-child-node/62489714#62489714" target="_blank">https://stackoverflow.com/questions/62489105/php-tree-get-list-of-all-parents-of-child-node/62489714#62489714</a>