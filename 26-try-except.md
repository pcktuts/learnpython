---
layout: page
title: Try Except - Exception Handling 
permalink: /try-except/
nav_order: 20



---
# Try Except - Exception Handling
When an error occurs or technically we call it an exception, Python will throw an error message and application will exit. But in real applications even if error occurs we need to continue the working of the application. We can use `try` blocks for handling such kind of situations.

There are 3 blocks of code
* `try` block we can write the code which may run or fail.
* `except` block will handle the error, code inside this block will be executed when an error occurs.
* `finally` This block is optional and will be always executed whether we had an error or not.

```python
try:
    print(undefined_variable)
except NameError:
    print("An error occurred: variable is not defined")

print("Program continues running")
```

Output
{: .label .label-green }
```text
An error occurred: variable is not defined
Program continues running
```

## Handling specific kind of Exceptions

```python
try:
    num = int("abc")
    result = 10 / num
except ValueError:
    print("Invalid number format")
except ZeroDivisionError:
    print("Cannot divide by zero")
```

Output
{: .label .label-green }
```text
Invalid number format
```

## Generic Exception (`except Exception as e`)

If you don't know *which* error might happen (or want a final safety net), catch the base **`Exception`** class. Always put **specific exceptions first** and `Exception` **last**!

```python
try:
    items = [10, 20, 30]
    print(items[5])  # IndexError — not explicitly handled!
except ValueError:
    print("Invalid number format")
except ZeroDivisionError:
    print("Cannot divide by zero")
except Exception as e:
    print(f"Unexpected error ({type(e).__name__}): {e}")
```

Output
{: .label .label-green }
```text
Unexpected error (IndexError): list index out of range
```

> **Best Practice:** Always use `except Exception as e:` instead of a bare `except:`. A bare `except:` hides *everything* — even `Ctrl+C` (`KeyboardInterrupt`)! Catch specific errors whenever you can, and use `Exception` only as a fallback (for example, to log the error cleanly).


## Else
We can use `else` in `try` `except` block, `else` will be executed when there are no errors.

```python
try:
    result = 10 / 2
except ZeroDivisionError:
    print("Cannot divide by zero")
else:
    print("Division succeeded, result:", result)
```

Output
{: .label .label-green }
```text
Division succeeded, result: 5.0
```


## Finally
`finally` block will be always executed regardless of an error happended or not.This can be useful for cleaning up resources and closing objects which might use memory.

```python
try:
    result = 10 / 0
except ZeroDivisionError:
    print("Handled ZeroDivisionError")
finally:
    print("Cleanup: finally block always executes")
```

Output
{: .label .label-green }
```text
Handled ZeroDivisionError
Cleanup: finally block always executes
```

## Printing exception messages

```python
try:
    result = 10 / 0
except ZeroDivisionError as err:
    print(f"Error details: {err}")
```

Output
{: .label .label-green }
```text
Error details: division by zero
```


## Raise an exception
We can forcefully raise an exception using the `raise` keyword.

error
{: .label .label-red }
```python
age = -5
if age < 0:
    raise ValueError("Age cannot be negative")
```

Output
{: .label .label-red }
```text
Traceback (most recent call last):
  File "main.py", line 3, in <module>
    raise ValueError("Age cannot be negative")
ValueError: Age cannot be negative
```

error
{: .label .label-red }
```python
value = "hello"
if not isinstance(value, int):
    raise TypeError("Only integers are allowed")
```

Output
{: .label .label-red }
```text
Traceback (most recent call last):
  File "main.py", line 3, in <module>
    raise TypeError("Only integers are allowed")
TypeError: Only integers are allowed
```

