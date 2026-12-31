---
layout: page
title: Dictionary problems
permalink: /dictionary-problems/
nav_order: 8
parent: Dictionaries
---

# Dictionary problems

Try solving each problem yourself first before clicking **Show Solution**.

---

## Problem 1: Convert the below 2 lists into a dictionary using loops.

```python
keys = ['Ten', 'Twenty', 'Thirty']
values = [10, 20, 30]
```

required output
{: .label .label-green }
```text
{'Ten': 10, 'Twenty': 20, 'Thirty': 30}
```

<details markdown="1">
<summary>Show Solution</summary>

```python
keys = ['Ten', 'Twenty', 'Thirty']
values = [10, 20, 30]
result = {}

for i in range(len(keys)):
    result[keys[i]] = values[i]

print(result)
```

*(Built-in shortcut: `dict(zip(keys, values))`)*

</details>

---

## Problem 2: For the given dict swap the keys and values.

```python
my_dict = {"key1": "value1", "key2": "value2", "key3": "value3"}
```

required output
{: .label .label-green }
```text
{'value1': 'key1', 'value2': 'key2', 'value3': 'key3'}
```

<details markdown="1">
<summary>Show Solution</summary>

```python
my_dict = {"key1": "value1", "key2": "value2", "key3": "value3"}
swapped = {}

for key, value in my_dict.items():
    swapped[value] = key

print(swapped)
```

*(Comprehension shortcut: `{value: key for key, value in my_dict.items()}`)*

</details>

---

## Problem 3: Count the frequency of each word in a sentence.

```python
sentence = "python is easy and python is powerful"
```

required output
{: .label .label-green }
```text
{'python': 2, 'is': 2, 'easy': 1, 'and': 1, 'powerful': 1}
```

<details markdown="1">
<summary>Show Solution</summary>

```python
sentence = "python is easy and python is powerful"
counts = {}

for word in sentence.split():
    counts[word] = counts.get(word, 0) + 1

print(counts)
```

</details>

---

## Problem 4: Find the student with the highest marks.

```python
marks = {"Anu": 88, "Rahul": 95, "Diya": 91, "Kiran": 76}
```

required output
{: .label .label-green }
```text
Topper: Rahul (95)
```

<details markdown="1">
<summary>Show Solution</summary>

```python
marks = {"Anu": 88, "Rahul": 95, "Diya": 91, "Kiran": 76}
top_name = None
top_score = None

for name, score in marks.items():
    if top_score is None or score > top_score:
        top_name = name
        top_score = score

print(f"Topper: {top_name} ({top_score})")
```

*(Built-in shortcut: `top_name = max(marks, key=marks.get)`)*

</details>

---

## Problem 5: Merge two dictionaries and sum values for common keys.

```python
d1 = {"a": 100, "b": 200, "c": 300}
d2 = {"a": 300, "b": 200, "d": 400}
```

required output
{: .label .label-green }
```text
{'a': 400, 'b': 400, 'c': 300, 'd': 400}
```

<details markdown="1">
<summary>Show Solution</summary>

```python
d1 = {"a": 100, "b": 200, "c": 300}
d2 = {"a": 300, "b": 200, "d": 400}

merged = d1.copy()
for key, value in d2.items():
    merged[key] = merged.get(key, 0) + value

print(merged)
```

</details>

---

## Problem 6: Group a list of words by their first letter.

```python
words = ["apple", "ant", "ball", "bat", "cat"]
```

required output
{: .label .label-green }
```text
{'a': ['apple', 'ant'], 'b': ['ball', 'bat'], 'c': ['cat']}
```

<details markdown="1">
<summary>Show Solution</summary>

```python
words = ["apple", "ant", "ball", "bat", "cat"]
grouped = {}

for word in words:
    first_letter = word[0]
    if first_letter not in grouped:
        grouped[first_letter] = []
    grouped[first_letter].append(word)

print(grouped)
```

</details>
