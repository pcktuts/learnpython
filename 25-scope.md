---
layout: page
title: Scope
permalink: /scope/
nav_order: 25



---
# Scope

Scope means the life of a variable. We have mainly two scopes.
* Global scope
* Local scope

```python
global_var = "I am global"

def show_scope():
    local_var = "I am local"
    print(local_var)
    print(global_var)

show_scope()
print(global_var)
# print(local_var)  # Would raise NameError: not accessible outside function
```

Output
{: .label .label-green }
```text
I am local
I am global
I am global
```

## Global keyword
`global` is a keyword which makes the variable global.

```python
def create_global():
    global message
    message = "Created inside function"

create_global()
print(message)
```

Output
{: .label .label-green }
```text
Created inside function
```

Changing the global variable using the `global` keyword in local scope.

```python
counter = 10

def update_counter():
    global counter
    counter = 25

print("Before:", counter)
update_counter()
print("After:", counter)
```

Output
{: .label .label-green }
```text
Before: 10
After: 25
```





