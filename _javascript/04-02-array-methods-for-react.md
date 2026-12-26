---
layout: page
title: Array Methods (map, filter, find)
permalink: /javascript/array-methods-for-react/
nav_order: 2
parent: Arrays & Objects
---

# Array Methods for React (`map`, `filter`, `find`, `reduce`)

These methods **do not mutate** the original array — they return a **brand new array or value**, which is exactly what React requires.

```javascript
const tasks = [
  { id: 1, title: "HTML", done: true },
  { id: 2, title: "CSS", done: true },
  { id: 3, title: "JavaScript", done: false },
];
```

| Method | Returns | React Use Case |
|:-------|:--------|:---------------|
| `.map()` | New array (same length) | Rendering a list of components OR updating 1 item |
| `.filter()` | New array (smaller/equal) | Searching, filtering, OR **deleting** an item |
| `.find()` | First matching item or `undefined` | Finding a single record by `id` |
| `.some()` / `.every()` | `true` or `false` | Checking permissions, form checks |
| `.reduce()` | One combined value | Shopping cart totals, counts |

---

## 1. `.map()` — Transform Lists & Update One Item

```javascript
// Turn data into strings (in React, you return JSX: <li>{t.title}</li>!)
const titles = tasks.map((task) => task.title);
console.log(titles); // ["HTML", "CSS", "JavaScript"]

// Toggle task id=3 immutably (classic React state update!)
const toggled = tasks.map((task) =>
  task.id === 3 ? { ...task, done: !task.done } : task
);
console.log(toggled[2].done); // true (original tasks[2].done is still false!)
```

## 2. `.filter()` — Filter & Delete Immutably

```javascript
const pending = tasks.filter((task) => !task.done);
console.log(pending); // [{ id: 3, title: "JavaScript", done: false }]

// Delete task id=2 immutably
const afterDelete = tasks.filter((task) => task.id !== 2);
console.log(afterDelete.length); // 2
```

## 3. `.find()` — Pick One Item

```javascript
const task = tasks.find((t) => t.id === 2);
console.log(task?.title); // "CSS"
```

## 4. `.reduce()` — Calculate a Total

```javascript
const cart = [
  { name: "Mouse", price: 799, qty: 2 },
  { name: "Keyboard", price: 2499, qty: 1 },
];

const total = cart.reduce((sum, item) => sum + item.price * item.qty, 0);
console.log(total); // 4097
```

## 5. Method Chaining

```javascript
const pendingTitles = tasks
  .filter((task) => !task.done)
  .map((task) => task.title.toUpperCase());

console.log(pendingTitles); // ["JAVASCRIPT"]
```

Warning
{: .label .label-red }
Avoid mutating methods like `.push()`, `.pop()`, `.splice()`, or `.sort()` directly on React state arrays. Always copy first (`[...tasks].sort(...)`) or use `.map()` / `.filter()`.

## Run & Test

Save as `arrays.js` and run:

```bash
node arrays.js
```
