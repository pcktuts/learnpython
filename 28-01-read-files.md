---
layout: page
title: Read Files 
permalink: /read-files/
nav_order: 1
parent : Files
---


## Read Files

We can use the inbuilt `open()` function to read files. First, suppose we have a file named `sample.txt` in the same folder with these contents:

```text
Hello! Welcome to sample.txt.
This file is used for testing.
Good Luck!
```

Read the full file using a `with` block (recommended in Python because it automatically closes the file):

```python
with open("sample.txt", "r", encoding="utf-8") as file:
    print(file.read())
```

Output
{: .label .label-green }
```text
Hello! Welcome to sample.txt.
This file is used for testing.
Good Luck!
```

## Read only few characters of the file

```python
with open("sample.txt", "r", encoding="utf-8") as file:
    print(file.read(5))  # Reads the first 5 characters
```

Output
{: .label .label-green }
```text
Hello
```

## Read line by line

```python
with open("sample.txt", "r", encoding="utf-8") as file:
    print(file.readline().strip())
    print(file.readline().strip())
```

Output
{: .label .label-green }
```text
Hello! Welcome to sample.txt.
This file is used for testing.
```

## Read complete file line by line by looping

```python
with open("sample.txt", "r", encoding="utf-8") as file:
    for line in file:
        print(line.strip())
```

Output
{: .label .label-green }
```text
Hello! Welcome to sample.txt.
This file is used for testing.
Good Luck!
```

## Close files
We must always close files after we use it otherwise changes made to the file might not be visible sometimes and it will free up the memory as well.

```python
file = open("sample.txt", "r", encoding="utf-8")
print(file.readline().strip())
file.close()
```

Output
{: .label .label-green }
```text
Hello! Welcome to sample.txt.
```





