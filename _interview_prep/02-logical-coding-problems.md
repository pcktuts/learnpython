---
layout: page
title: Logical & Coding Problems
permalink: /interview-prep/logical-problems/
nav_order: 3
---

# Logical & Coding Problems (Click to View Solutions)

Try solving each problem in Python **before** revealing the solution. Always think about **Time** and **Space** complexity!

---

## 1. Check Palindrome (Ignoring Spaces & Case)
Return `True` if a string reads the same forward and backward (ignoring non-alphanumeric chars and case).
*Input:* `"A man, a plan, a canal: Panama"` → *Output:* `True`

<details markdown="1">
<summary>Show Solution</summary>

```python
def is_palindrome(s: str) -> bool:
    left, right = 0, len(s) - 1
    while left < right:
        while left < right and not s[left].isalnum():
            left += 1
        while left < right and not s[right].isalnum():
            right -= 1
        if s[left].lower() != s[right].lower():
            return False
        left += 1
        right -= 1
    return True
```

**Complexity:** Time `O(n)` · Space `O(1)` (two pointers).

</details>

---

## 2. Two Sum
Given a list of integers `nums` and a `target`, return the indices of the two numbers that add up to `target`.
*Input:* `nums = [2, 7, 11, 15], target = 9` → *Output:* `[0, 1]`

<details markdown="1">
<summary>Show Solution</summary>

```python
def two_sum(nums: list[int], target: int) -> list[int]:
    seen: dict[int, int] = {}
    for i, num in enumerate(nums):
        needed = target - num
        if needed in seen:
            return [seen[needed], i]
        seen[num] = i
    return []
```

**Complexity:** Time `O(n)` · Space `O(n)` (hash map beats `O(n²)` nested loops).

</details>

---

## 3. Valid Anagram
Return `True` if two strings contain the exact same characters with the same frequencies.
*Input:* `"listen"`, `"silent"` → *Output:* `True`

<details markdown="1">
<summary>Show Solution</summary>

```python
def is_anagram(s: str, t: str) -> bool:
    if len(s) != len(t):
        return False
    count: dict[str, int] = {}
    for ch in s:
        count[ch] = count.get(ch, 0) + 1
    for ch in t:
        count[ch] = count.get(ch, 0) - 1
        if count[ch] < 0:
            return False
    return True
```

**Complexity:** Time `O(n)` · Space `O(1)` for fixed alphabet (or `O(k)` unique chars).

</details>

---

## 4. First Non-Repeating Character
Return the first character that appears exactly once (or `None` if all repeat).
*Input:* `"aabbcddex"` → *Output:* `"c"`

<details markdown="1">
<summary>Show Solution</summary>

```python
def first_unique(s: str) -> str | None:
    counts: dict[str, int] = {}
    for ch in s:
        counts[ch] = counts.get(ch, 0) + 1
    for ch in s:
        if counts[ch] == 1:
            return ch
    return None
```

**Complexity:** Time `O(n)` · Space `O(k)`.

</details>

---

## 5. Second Largest Unique Number
Find the second largest **distinct** number in a list without calling `sort()`.
*Input:* `[10, 5, 20, 20, 8]` → *Output:* `10`

<details markdown="1">
<summary>Show Solution</summary>

```python
def second_largest(nums: list[int]) -> int | None:
    first = second = None
    for n in nums:
        if n == first or n == second:
            continue
        if first is None or n > first:
            second = first
            first = n
        elif second is None or n > second:
            second = n
    return second
```

**Complexity:** Time `O(n)` · Space `O(1)`.

</details>

---

## 6. FizzBuzz (1 to N)
Print `"Fizz"` for multiples of 3, `"Buzz"` for 5, `"FizzBuzz"` for both, else the number.

<details markdown="1">
<summary>Show Solution</summary>

```python
def fizz_buzz(n: int) -> list[str]:
    result = []
    for i in range(1, n + 1):
        if i % 15 == 0:
            result.append("FizzBuzz")
        elif i % 3 == 0:
            result.append("Fizz")
        elif i % 5 == 0:
            result.append("Buzz")
        else:
            result.append(str(i))
    return result
```

**Complexity:** Time `O(n)` · Space `O(n)`.

</details>

---

## 7. Remove Duplicates Preserving Order
Return a list with duplicates removed while keeping the **first** occurrence order.
*Input:* `[3, 1, 3, 2, 1, 4]` → *Output:* `[3, 1, 2, 4]`

<details markdown="1">
<summary>Show Solution</summary>

```python
def unique_ordered(nums: list[int]) -> list[int]:
    seen = set()
    result = []
    for n in nums:
        if n not in seen:
            seen.add(n)
            result.append(n)
    return result
```

*(Shortcut in Python 3.7+: `list(dict.fromkeys(nums))`.)*
**Complexity:** Time `O(n)` · Space `O(n)`.

</details>

---

## 8. Valid Parentheses (Stack)
Return `True` if brackets `()[]{}` are opened and closed in the valid order.
*Input:* `"({[]})"` → `True` · `"([)]"` → `False`

<details markdown="1">
<summary>Show Solution</summary>

```python
def is_valid_brackets(s: str) -> bool:
    pairs = {")": "(", "]": "[", "}": "{"}
    stack: list[str] = []
    for ch in s:
        if ch in pairs:
            if not stack or stack.pop() != pairs[ch]:
                return False
        else:
            stack.append(ch)
    return not stack
```

**Complexity:** Time `O(n)` · Space `O(n)`.

</details>

---

## 9. Move All Zeros to End (In-Place)
Move all `0`s to the end of `nums` while keeping non-zero order unchanged.
*Input:* `[0, 1, 0, 3, 12]` → *Output:* `[1, 3, 12, 0, 0]`

<details markdown="1">
<summary>Show Solution</summary>

```python
def move_zeros(nums: list[int]) -> list[int]:
    write = 0
    for read in range(len(nums)):
        if nums[read] != 0:
            nums[write], nums[read] = nums[read], nums[write]
            write += 1
    return nums
```

**Complexity:** Time `O(n)` · Space `O(1)`.

</details>

---

## 10. Longest Substring Without Repeating Characters
Return the length of the longest substring with all unique characters (classic sliding window!).
*Input:* `"abcabcbb"` → *Output:* `3` (`"abc"`)

<details markdown="1">
<summary>Show Solution</summary>

```python
def length_of_longest_substring(s: str) -> int:
    last_seen: dict[str, int] = {}
    left = 0
    best = 0
    for right, ch in enumerate(s):
        if ch in last_seen and last_seen[ch] >= left:
            left = last_seen[ch] + 1
        last_seen[ch] = right
        best = max(best, right - left + 1)
    return best
```

**Complexity:** Time `O(n)` · Space `O(min(n, alphabet))`.

</details>
