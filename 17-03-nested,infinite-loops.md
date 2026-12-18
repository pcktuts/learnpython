---
layout: page
title: nested loops, infinite loops
permalink: /nested-loops-infinite-loops/
nav_order: 3
parent: Loops

---
# Nested loops

In python we can have one loop inside another loop. Such kinds of loops are called nested loops.

### Example: printing multiplication table with nested for loops

```python
for i in range(1, 4):
    for j in range(1, 4):
        print(f"{i} x {j} = {i * j}")
    print("---")
```

Output
{: .label .label-green }
```text
1 x 1 = 1
1 x 2 = 2
1 x 3 = 3
---
2 x 1 = 2
2 x 2 = 4
2 x 3 = 6
---
3 x 1 = 3
3 x 2 = 6
3 x 3 = 9
---
```

# Infinite loops

A loop which runs forever are called `inifinite` loops. It will make our system crash as the program never finishes. We must be very careful while dealing with loops so that we can avoid this situation.

warning, it might crash your system
{: .label .label-red }

```python
# Infinite loop example (press Ctrl + C to stop if you run this)
count = 1
while count > 0:
    print(count)
    count += 1  # Condition count > 0 never becomes False
```

Output (continues indefinitely)
{: .label .label-red }
```text
1
2
3
4
...
```

