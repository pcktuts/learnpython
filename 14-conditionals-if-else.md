---
layout: page
title: Conditionals if else
permalink: /conditionals-if-else/
nav_order: 14
---
# Conditionals `if else`
Programming can be used to perform certain actions based upon certain conditions. We use `if else` statements to perform such decision making actions in a program. Understanding `if else` is really important then only you can write real world applications.

## Syntax

```python
if(boolean condition):
    #code to be executed if true
else:
    #code to be executed if false
```

Consider few real life examples
* You can apply for a license if you are 18 years old
* You can go abroad if you have a passport and a visa
* We can watch the movie if we got 2 tickets else we can go to the park

Now let's try to convert the above statements into a python program

```python
age = 20
if age >= 18:
    print("You can apply for a license")

has_passport = True
has_visa = True
if has_passport and has_visa:
    print("You can go abroad")

tickets = 1
if tickets >= 2:
    print("We can watch the movie")
else:
    print("We can go to the park")
```

Output
{: .label .label-green }
```text
You can apply for a license
You can go abroad
We can go to the park
```

## Golden rule in Python - Indentation
Python relies on Indentation(Whitespace) before a line to define a `scope`. Other languages uses curly brackets `{}` for that. Let's examine the difference between `if else` in `Javascript` and `Python` 

### Javascript if else
Here we use `curly {}` brackets, So space ie indentation doesn't matter, you can write code with any spaces as long as `{} brackets` are closed correctly.

```js
let x = 10;
if(x > 7) {
    console.log("x is greater");
} else {
    console.log("x is lesser");
}
```
## **In Python indendation ie space matters, below code won't run**
<br>

error
{: .label .label-red }

```python
x = 10
if x > 7:
print("x is greater")
```

Output
{: .label .label-red }
```text
  File "main.py", line 3
    print("x is greater")
    ^
IndentationError: expected an indented block after 'if' statement on line 2
```

## If we have multiple condition blocks we can use `elif`

### Some rules to note

* We can use any number of `elif` but there must be only one `else`
* `elif`, `else` are optional in a `if` statement
* Only one block of code is executed at a time
* `else` block doesn't need a condition

## Syntax
```python
if condition1:
    print("condition1 is true")
elif condition2:
    print("condition2 is true")
else:
    print("both the above conditions are false")
```
```python
score = 78

if score >= 90:
    print("Grade: A")
elif score >= 75:
    print("Grade: B")
elif score >= 60:
    print("Grade: C")
else:
    print("Grade: D")
```

Output
{: .label .label-green }
```text
Grade: B
```

## Nested if else

We can have `if` condition inside another `if`. Such kind of conditionals are called `nested if`

```python
age = 22
has_id = True

if age >= 18:
    if has_id:
        print("Entry allowed")
    else:
        print("ID required")
else:
    print("Underage: entry denied")
```

Output
{: .label .label-green }
```text
Entry allowed
```

## The pass Statement
`if` statement cannot be empty, but if you want to put it for empty for some reason you can use a `pass` statement.

```python
x = 10
if x > 5:
    pass  # Placeholder for future logic
print("Done")
```

Output
{: .label .label-green }
```text
Done
```

## Reserved Keywords
In a computer language, a reserved word (also known as a reserved identifier) is a word that cannot be used as an identifier, such as the name of a variable, function, or label – it is "reserved from use". In the above examples we have used few of them such as `if`, `else`, `elif`, `pass` and there are more, that we will learn later.

### So what is the importance of reserved keywords?
* You cannot create a variable name with one of the reserved name.

error
{: .label .label-red }
```python
if = 10
```

Output
{: .label .label-red }
```text
  File "main.py", line 1
    if = 10
       ^
SyntaxError: invalid syntax
```