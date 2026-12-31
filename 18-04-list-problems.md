---
layout: page
title: List Problems
permalink: /list-problems/
nav_order: 4
parent: More about Lists
---

# List Problems

Try solving each problem yourself first before clicking **Show Solution**.

---

## Problem 1: Write a program to find the sum of all elements of a list.

```python
my_list = [1, 5, 6, 4]

# Required output = 1 + 5 + 6 + 4 = 16
```

<details markdown="1">
<summary>Show Solution</summary>

```python
my_list = [1, 5, 6, 4]
total = 0

for num in my_list:
    total += num

print(total)  # 16
```

*(Built-in shortcut: `print(sum(my_list))`)*

</details>

---

## Problem 2: Sort a numerical list without using the inbuilt python methods.

```python
my_list = [1, 5, 26, 1, 3]

# Required output = [1, 1, 3, 5, 26]
```

<details markdown="1">
<summary>Show Solution</summary>

```python
my_list = [1, 5, 26, 1, 3]
n = len(my_list)

for i in range(n):
    for j in range(0, n - i - 1):
        if my_list[j] > my_list[j + 1]:
            my_list[j], my_list[j + 1] = my_list[j + 1], my_list[j]

print(my_list)  # [1, 1, 3, 5, 26]
```

</details>

---

## Problem 3: From an alphabetic list select words which contain vowels into a new list and display.

```python
my_list = ["hello", "hmm", "plkjy", "how are you"]

# Required output = ["hello", "how are you"]
```

<details markdown="1">
<summary>Show Solution</summary>

```python
my_list = ["hello", "hmm", "plkjy", "how are you"]
vowels = "aeiou"
result = []

for word in my_list:
    if any(ch in vowels for ch in word.lower()):
        result.append(word)

print(result)  # ['hello', 'how are you']
```

</details>

---

## Problem 4: From an alphabetic list select the unique characters and concatenate them and print as a string.

```python
my_list = ["hello", "hmm", "how are you"]

# Required output = helomwaryu
```

<details markdown="1">
<summary>Show Solution</summary>

```python
my_list = ["hello", "hmm", "how are you"]
unique = ""

for word in my_list:
    for ch in word:
        if ch != " " and ch not in unique:
            unique += ch

print(unique)  # helomwaryu
```

</details>

---

## Problem 5: Find the second largest unique number in a list.

```python
my_list = [12, 45, 7, 45, 23, 19]

# Required output = 23
```

<details markdown="1">
<summary>Show Solution</summary>

```python
my_list = [12, 45, 7, 45, 23, 19]
first = second = None

for num in my_list:
    if num == first or num == second:
        continue
    if first is None or num > first:
        second = first
        first = num
    elif second is None or num > second:
        second = num

print(second)  # 23
```

</details>

---

## Problem 6: Split a list into even and odd numbers using loops.

```python
numbers = [10, 3, 22, 7, 8, 15, 4]
```

required output
{: .label .label-green }
```text
Even: [10, 22, 8, 4]
Odd: [3, 7, 15]
```

<details markdown="1">
<summary>Show Solution</summary>

```python
numbers = [10, 3, 22, 7, 8, 15, 4]
evens = []
odds = []

for num in numbers:
    if num % 2 == 0:
        evens.append(num)
    else:
        odds.append(num)

print("Even:", evens)
print("Odd:", odds)
```

</details>
