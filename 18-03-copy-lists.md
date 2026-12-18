---
layout: page
title: Copy Lists
permalink: /copy-lists/
nav_order: 3
parent: More about Lists

---
# Copy List 

### You cannot copy a list simply by list2 = list1, Why?

Let's try that and see what happens

`list1` and `list2` referes to the same location in the memory so any change made to `list2` will affects `list1` as well.

```python
list1 = [1, 2, 3]
list2 = list1
list2.append(4)

print("list1:", list1)
print("list2:", list2)
```

Output
{: .label .label-green }
```text
list1: [1, 2, 3, 4]
list2: [1, 2, 3, 4]
```

### So how to copy a list? Use the inbuilt `copy()` method or we can use the `list()` constructor.

```python
list1 = [1, 2, 3]
list2 = list1.copy()
list3 = list(list1)

list2.append(4)
list3.append(5)

print("list1:", list1)
print("list2:", list2)
print("list3:", list3)
```

Output
{: .label .label-green }
```text
list1: [1, 2, 3]
list2: [1, 2, 3, 4]
list3: [1, 2, 3, 5]
```