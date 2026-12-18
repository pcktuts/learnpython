---
layout: page
title: Sets
permalink: /sets/
nav_order: 22 

---
# Sets 
Set is a collection which is unorderd and unindexed. Sets are created using curly brackets `{}`

## Syntax

```python
my_set = {'Messi', 'Ronaldo', 'Neymer'}
```

```python
players = {"Messi", "Ronaldo", "Neymar", "Messi"}
print(players)  # Duplicate 'Messi' is automatically removed
print(type(players))
```

Output (item order may vary because sets are unordered)
{: .label .label-green }
```text
{'Ronaldo', 'Messi', 'Neymar'}
<class 'set'>
```

## Properties of Sets
* Sets are unorderd.
* Sets are unchangable.
* Sets do not allow duplicates.
* Set can contain different data types.
* Type of set is `<class 'set'>`

## Access set items

We cannot access items by index or key but we can loop through items.

```python
players = {"Messi", "Ronaldo", "Neymar"}
for player in players:
    print(player)

print("Messi" in players)
```

Output (item order may vary)
{: .label .label-green }
```text
Ronaldo
Messi
Neymar
True
```


## Change items

Once set is created we cannot change it's items but we can add new items.

```python
players = {"Messi", "Ronaldo"}
players.add("Neymar")
players.update(["Mbappe", "Haaland"])
print(players)
```

Output (item order may vary)
{: .label .label-green }
```text
{'Messi', 'Ronaldo', 'Neymar', 'Mbappe', 'Haaland'}
```


## Remove items

We can one of these two methods to remove items from a set.

* `remove()` - If the item doesn't exists on set remove will **throw an error**.
* `discard()` - If the item doesn't exists on set discard will **not raise an error**.

```python
players = {"Messi", "Ronaldo", "Neymar"}
players.discard("Unknown")  # Safe: no error if missing
players.remove("Neymar")
print(players)

# Calling players.remove("Unknown") would raise KeyError
```

Output (item order may vary)
{: .label .label-green }
```text
{'Messi', 'Ronaldo'}
```



















