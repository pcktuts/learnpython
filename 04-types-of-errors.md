---
layout: page
title: Types of Errors
permalink: /types-of-errors/
nav_order: 4
---
# Types of Errors

1. Syntax Error
2. Runtime Error
3. Semantic Error

## Syntax Error
Syntax is rules of the programming lanugage such as which character are valid and which characters are not, Like the grammar in the English.

* If there is any syntax error the code is not going to run

In the below example we are missing the closing `"` double quotes which will throw the syntax error.

Error
{: .label .label-red }
```python
print("Hello, World!)
```

Output
{: .label .label-red }
```text
  File "main.py", line 1
    print("Hello, World!)
          ^
SyntaxError: unterminated string literal (detected at line 1)
```

## Run Time error
* If there is a run time error some part of the code may give an output

Error
{: .label .label-red }
```python
print("Starting calculation...")
result = 10 / 0
print(result)
```

Output
{: .label .label-red }
```text
Starting calculation...
Traceback (most recent call last):
  File "main.py", line 2, in <module>
    result = 10 / 0
             ~~~^~~
ZeroDivisionError: division by zero
```

## Semantic Error
* This can be the most difficult to fix. There won't be any error actually. But it might not be what the programmer intended.

```python
# Intended: calculate the average of 10 and 20 (expected: 15.0)
num1 = 10
num2 = 20
average = num1 + num2 / 2  # Missing parentheses: (num1 + num2) / 2
print(f"Average: {average}")
```

Output
{: .label .label-green }
```text
Average: 20.0
```

## In general what can happen if things goes wrong
1. Program crashes, stops running
2. Program runs forever such as infinite loop.
3. Program gives an answer but different than expected

**Think about the syntax and semantics carefully while you write a program, Then only you will get the output what you intended**