---
layout: page
title: Write/Create Files 
permalink: /write-files/
nav_order: 2
parent : Files
---


## Write Files

We can write contents to a file in two ways. 
* `a` - Append mode - will append or add contents to then end of the file.
* `w` - Write mode - will overwrite any existing contents of the file.

## Append mode example

```python
with open("notes.txt", "a", encoding="utf-8") as file:
    file.write("Appending a new line!\n")

with open("notes.txt", "r", encoding="utf-8") as file:
    print(file.read())
```

Output
{: .label .label-green }
```text
Appending a new line!
```

## Write mode example

```python
with open("notes.txt", "w", encoding="utf-8") as file:
    file.write("Previous content is overwritten.\n")

with open("notes.txt", "r", encoding="utf-8") as file:
    print(file.read())
```

Output
{: .label .label-green }
```text
Previous content is overwritten.
```

## Create files
We can create files using the `open()` function by using different methods.

| mode        | description        
|:-------------|:------------------|
| x           | Create - will create a file, returns an error if the file exist 
| a | Append - will create a file if the specified file does not exist  | 
| w           | Write - will create a file if the specified file does not exist     |


```python
try:
    with open("new_file.txt", "x", encoding="utf-8") as file:
        file.write("Created with mode 'x'\n")
    print("File created successfully!")
except FileExistsError:
    print("File already exists!")
```

Output
{: .label .label-green }
```text
File created successfully!
```