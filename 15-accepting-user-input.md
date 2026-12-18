---
layout: page
title: Accepting User input
permalink: /accepting-user-input/
nav_order: 15
---
# Accepting User input
While creating real applications we need to accept input from a user and perform calculations based upon that input. In Python we can use the inbuilt function called `input()` for that.

Let's try asking some basic informations from a user.

```python
name = input("Enter your name: ")
city = input("Enter your city: ")
print(f"Hello {name}, welcome from {city}!")
```

Example Output
{: .label .label-green }
```text
Enter your name: Anu
Enter your city: Kochi
Hello Anu, welcome from Kochi!
```

## `input()` always returns a string
No matter whether you typed a number or string the default data type of all the inputs are always a string. We can use the explicit type casting if we want to convert it. Let's prove it from the below example.

```python
age_text = input("Enter your age: ")
print("Before conversion:", type(age_text))

age = int(age_text)
print("After conversion:", type(age))
print(f"Next year you will be {age + 1}")
```

Example Output
{: .label .label-green }
```text
Enter your age: 21
Before conversion: <class 'str'>
After conversion: <class 'int'>
Next year you will be 22
```