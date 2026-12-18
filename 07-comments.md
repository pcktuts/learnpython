---
layout: page
title: Comments
permalink: /comments/
nav_order: 7
---
# Comments

* Comments can be used to explain a code.
* Python intrepreter ignores the comments by default.
* Comments can be also used to create documentations for the software such as docstring.
* As comments are like a notes you can write anything you want ie no need to worry about Python syntax inside a comment block.

## Creating a comment in Python

```python
# This is a comment
print("Hello, World!")
```

Output
{: .label .label-green }
```text
Hello, World!
```

Comments can be also added after the code like this

```python
print("Hello, Python!")  # This is an inline comment
```

Output
{: .label .label-green }
```text
Hello, Python!
```

## Multi line comments
You can use the below syntax to create multi line comments in python. There is tripple quotes as opening and closing. You can use either double quotes or single quotes for this, Both are valid.

```python
"""
This is a multi-line comment
written across more than
just one line.
"""
print("Multi-line comments are ignored by Python")
```

Output
{: .label .label-green }
```text
Multi-line comments are ignored by Python
```
## How can we avoid writing unecessary comments by meaningful code?
Bad practice
{: .label .label-red }
```python
x = "Kochi" # This is place
u = "Searching for a Job" # This is employment status
```
Replace the above comments with meaningful code.

Good practice
{: .label .label-green }
```python
place = "Kochi" 
employment_status = "Searching for a Job"
```
In the above code we do not need to add comments as the code is self explanatory. 