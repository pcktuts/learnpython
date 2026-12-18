---
layout: page
title: Escape characters
permalink: /escape-characters/
nav_order: 5
parent: Strings

---
# Escape characters
Escape characters allows us to include special characters while we print a string. To do this, simply add a backslash `\` before the character you want to escape.
<br><br><br>
In the below code we tried to print single quote `'` in the out put. But in python it has a special meaning so Python tried to close that string there because it was opened at the beginning. So now this became a syntax error.
<br>

error
{: .label .label-red }
```python
print('It's a sunny day')
```

Output
{: .label .label-red }
```text
  File "main.py", line 1
    print('It's a sunny day')
                           ^
SyntaxError: unterminated string literal (detected at line 1)
```

## Solution: Add an escape character
When we add an escape character before a character, then python will not consider it as it's syntax. It will print it exactly as it is.

```python
print('It\'s a sunny day')
```

Output
{: .label .label-green }
```text
It's a sunny day
```

## Adding new lines in String
We can add new lines in strings using `\n`

```python
print("Hello\nWorld")
```

Output
{: .label .label-green }
```text
Hello
World
```

## Adding tab in String
We can add tab in strings using `\t`

```python
print("Name:\tAlice")
```

Output
{: .label .label-green }
```text
Name:	Alice
```

## What if we want to escape `\` itself?
Suppose if we want `\` to be part of our output how we can do that?. We can put double `\\` so that first `\` will be treated as an escape character so that the second one will be printed out.

```python
print("C:\\Users\\Student")
```

Output
{: .label .label-green }
```text
C:\Users\Student
```

# Raw strings
A raw string can be used by prefixing the string with **`r`** or **`R`**, which allows for backslashes to be included without the need to escape them. 

```python
print(r"C:\Users\Student\new_folder")
```

Output
{: .label .label-green }
```text
C:\Users\Student\new_folder
```

But if `\(backslash)` comes at the end in raw string it will throw an error.

error
{: .label .label-red }
```python
print(r"C:\Users\Student\")
```

Output
{: .label .label-red }
```text
  File "main.py", line 1
    print(r"C:\Users\Student\")
          ^
SyntaxError: unterminated string literal (detected at line 1)
```
