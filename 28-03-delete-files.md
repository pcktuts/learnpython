---
layout: page
title: Delete Files 
permalink: /delete-files/
nav_order: 3
parent : Files
---


## Delete Files

We can make use of the inbuilt `os` module in Python to delete files. It is always safer to check whether the file exists before deleting it.

```python
import os

file_name = "notes.txt"

if os.path.exists(file_name):
    os.remove(file_name)
    print(f"{file_name} deleted successfully.")
else:
    print(f"The file {file_name} does not exist.")
```

Output (if `notes.txt` does not exist)
{: .label .label-green }
```text
The file notes.txt does not exist.
```

## Remove a folder
**We can delete only empty folders**

```python
import os
os.rmdir("Downloads")
```