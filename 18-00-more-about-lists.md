---
layout: page
title: More about Lists
permalink: /more-about-lists/
nav_order: 18
has_children: true

---
# More about Lists 
We need to look some more features of lists now as we have learned concepts like `loops` now. Let's see how this can be useful in a `list`.

## Access each items in a List using `loops`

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

## Loop a list using it's `index` with `range()` function

```python
fruits = ["apple", "banana", "cherry"]
for i in range(len(fruits)):
    print(i, fruits[i])
```

Output
{: .label .label-green }
```text
0 apple
1 banana
2 cherry
```

## Creating a List from a string

```python
word = "Python"
letters = list(word)
print(letters)

sentence = "Learn Python Programming"
words = sentence.split()
print(words)
```

Output
{: .label .label-green }
```text
['P', 'y', 't', 'h', 'o', 'n']
['Learn', 'Python', 'Programming']
```

## Create a string from a list

```python
words = ["Learn", "Python", "Programming"]
sentence = " ".join(words)
print(sentence)
```

Output
{: .label .label-green }
```text
Learn Python Programming
```