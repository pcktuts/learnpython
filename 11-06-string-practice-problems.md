---
layout: page
title: String practice problems
permalink: /string-practice-problems/
nav_order: 6
parent: Strings
comments: true
---

# String practice problems

Try solving each problem yourself first before clicking **Show Solution**.

---

## Problem 1:
For a given string print the last `3` characters in reverse order.

Example 1 : input (`"Hello world"`) -> output (`"dlr"`).

```python
input_str = "Hello world"
```

required output
{: .label .label-green }
```text
dlr
```

Example 2 : input (`"start coding js"`) -> output (`"sj "`) `Note the space character in the output`.

```python
input_str = "start coding js"
```

required output
{: .label .label-green }
```text
sj 
```

<details markdown="1">
<summary>Show Solution</summary>

```python
input_str = "Hello world"
print(input_str[-1:-4:-1])
```

*(Alternative: `print(input_str[-3:][::-1])`)*

</details>

---

## Problem 2:
Given two strings, `s1` and `s2`, create a new string by appending the length of `s2` in the middle of `s1` considering the length of `s1` is even.

```python
s1 = "play"
s2 = "football"
```

The length of `s2` is `8` so the output becomes.

required output
{: .label .label-green }
```text
pl8ay
```

<details markdown="1">
<summary>Show Solution</summary>

```python
s1 = "play"
s2 = "football"

mid = len(s1) // 2
result = s1[:mid] + str(len(s2)) + s1[mid:]
print(result)
```

</details>

---

## Problem 3:
Given a string like below, compress consecutive repeated characters by placing the count before the character (skip the count if it is `1`). Accept input from the console.

Example 1:
For a given input string `aabceeetpp`

required output
{: .label .label-green }
```text
2abc3et2p
```

Example 2:
For a given input string `kkpppzeeett`

required output
{: .label .label-green }
```text
2k3pz3e2t
```

<details markdown="1">
<summary>Show Solution</summary>

```python
text = input("Enter a string: ")

if not text:
    print("")
else:
    result = ""
    count = 1
    for i in range(1, len(text)):
        if text[i] == text[i - 1]:
            count += 1
        else:
            result += (str(count) if count > 1 else "") + text[i - 1]
            count = 1
    result += (str(count) if count > 1 else "") + text[-1]
    print(result)
```

</details>

---

## Problem 4: Check if a String is a Palindrome
Accept a word from the user and print `"Palindrome"` if it reads the same forwards and backwards (ignoring case), otherwise print `"Not a palindrome"`.

Example 1: input (`"Madam"`) -> output (`"Palindrome"`).
Example 2: input (`"Python"`) -> output (`"Not a palindrome"`).

<details markdown="1">
<summary>Show Solution</summary>

```python
word = input("Enter a word: ")
cleaned = word.lower()

if cleaned == cleaned[::-1]:
    print("Palindrome")
else:
    print("Not a palindrome")
```

</details>

---

## Problem 5: Count Vowels and Consonants
For a given string, count how many vowels (`a, e, i, o, u`) and consonants it contains (ignore spaces and punctuation).

```python
text = "Hello World"
```

required output
{: .label .label-green }
```text
Vowels: 3
Consonants: 7
```

<details markdown="1">
<summary>Show Solution</summary>

```python
text = "Hello World"
vowels = "aeiou"
vowel_count = 0
consonant_count = 0

for ch in text.lower():
    if ch.isalpha():
        if ch in vowels:
            vowel_count += 1
        else:
            consonant_count += 1

print(f"Vowels: {vowel_count}")
print(f"Consonants: {consonant_count}")
```

</details>

---

## Problem 6: Mask an Email Address
Given an email address, hide all characters of the username except the first character, replacing them with `*`.

```python
email = "rahul@example.com"
```

required output
{: .label .label-green }
```text
r****@example.com
```

<details markdown="1">
<summary>Show Solution</summary>

```python
email = "rahul@example.com"
username, domain = email.split("@")
masked = username[0] + "*" * (len(username) - 1) + "@" + domain
print(masked)
```

</details>
