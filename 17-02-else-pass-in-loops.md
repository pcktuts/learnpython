---
layout: page
title: else, pass in loops
permalink: /else-pass-in-loops/
nav_order: 2
parent: Loops

---
# else, pass in loops

## else 

We can use `else` in loops too, it will be executed when the loops finishes it's execution.

```python
for i in range(1, 4):
    print(i)
else:
    print("Loop finished successfully!")
```

Output
{: .label .label-green }
```text
1
2
3
Loop finished successfully!
```

## pass
For some reasons if we need to skip the content of the loop, we can use the `pass` statement like we used in `if else`

```python
for item in [1, 2, 3]:
    pass  # Empty loop placeholder
print("Done")
```

Output
{: .label .label-green }
```text
Done
```
