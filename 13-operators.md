---
layout: page
title: Operators
permalink: /operators/
nav_order: 13
---
# Operators
Like we perform an arithmetic operation on a calculator we can perform different kinds of operations with python. Python is not limited to just arithmetic operations. 

## In Python we have these different kinds of operators
1. Arithmetic operators
1. Assignment operators
3. Comparison operators
4. Logical operators
5. Identity operators
6. Membership operators
7. Bitwise operators

We will learn about the mostly used first `6` operators here.
## 1. Arithmetic Operators

We can perform normal mathematical operations with python with values and numeric variables.

```python
a = 15
b = 4

print("Addition:", a + b)
print("Subtraction:", a - b)
print("Multiplication:", a * b)
print("Division:", a / b)
print("Floor Division:", a // b)
print("Modulus:", a % b)
print("Exponentiation:", a ** b)
```

Output
{: .label .label-green }
```text
Addition: 19
Subtraction: 11
Multiplication: 60
Division: 3.75
Floor Division: 3
Modulus: 3
Exponentiation: 50625
```

## Assignment Operators
We can assign values to variables using the assignment operator. Some of the commonly used ones are listed below.

| Operator        | How to use it          | Alternative syntax |
|:-------------|:------------------|:------|
| =            | x = 10                    | No alternative syntax  |
| +=           | x += 10                   | x = x + 10  |
| -=           | x -= 10                   | x = x - 10  |
| *=           | x *= 10                   | x = x * 10  |
| /=           | x /= 10                   | x = x / 10  |
| %=           | x %= 10                   | x = x % 10  |
| //=          | x //= 10                  | x = x // 10 |
| **=          | x **= 10                  | x = x ** 10 |

## Comparison Operators
Comparison Operators are used to compare two values, these are commonly used in `if else` statements which we will learn later.

**Points to note: the output of the comparison operator will be always a boolean**


| Operator        | Name         | How to use it |
|:-------------|:------------------|:------|
| ==            | Equal                    | x == y  |
| !=            | Not equal                | x != y  |
| >             | Greater than             | x > y  |
| <             | Less than                | x < y  |
| >=            | Greater than or equal to | x >= y  |
| <=            | Less than or equal to    | 	x <= y  |

## Logical Operators
We can combine multiple comparison operators with the below logical operators. Let's see how it works. In Python we have three logical operators.
1. and
2. or
3. not

## 1. `and` operator
<br>

`and` operator will return `True` only if both condtions are `True`. It has `2` operands. 

### Syntax
### `condition1 and condition2`


| condition1        | condition2         | output |
|:-------------|:------------------|:------|
| True           | True                    | True  |
| True           | False                    | False  |
| False           | True                    | False  |
| False           | False                    | False  |

### Example

```python
age = 25
has_license = True

print(age >= 18 and has_license)
print(age >= 18 and False)
```

Output
{: .label .label-green }
```text
True
False
```

## 2. `or` operator
<br>

`or` operator will return `True` if one of the statements is true. It has `2` operands. 

### Syntax
### `condition1 or condition2`


| condition1        | condition2         | output |
|:-------------|:------------------|:------|
| True           | True                    | True  |
| True           | False                    | True  |
| False           | True                    | True  |
| False           | False                    | False  |

### Example

```python
is_weekend = False
is_holiday = True

print(is_weekend or is_holiday)
print(is_weekend or False)
```

Output
{: .label .label-green }
```text
True
False
```

## 3. `not` operator
<br>

`not` operator will reverse the result, returns `False` if the result is `True`. It has only `1` operands. 

### Syntax
### `not condition`


| condition        | output        
|:-------------|:------------------|:
| True         | False                  
| False        | True                  
               

### Example

```python
is_raining = False
print(not is_raining)

is_logged_in = True
print(not is_logged_in)
```

Output
{: .label .label-green }
```text
True
False
```

## Membership Operators

It is used to check if a sequence is present in an object.

| Operator        | Explanation         | Example |
|:-------------|:------------------|:------|
| `in`           | Returns True if a sequence with the specified value is present in the object            | x in y  |
| `not in`           | Returns True if a sequence with the specified value is not present in the object                    | x not in y  |

## Example

```python
fruits = ["apple", "banana", "cherry"]

print("banana" in fruits)
print("mango" not in fruits)
print("P" in "Python")
```

Output
{: .label .label-green }
```text
True
True
True
```

