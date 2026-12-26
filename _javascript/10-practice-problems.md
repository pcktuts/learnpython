---
layout: page
title: Practice Problems
permalink: /javascript/practice-problems/
nav_order: 11
---

# Practice Problems (React-Focused JavaScript)

Solve each problem in a `.js` file and run it with `node practice.js` before opening the solution.

---

## Problem 1: Immutable Toggle & Delete
Given:
```javascript
const tasks = [
  { id: 1, title: "HTML", done: true },
  { id: 2, title: "JS", done: false },
  { id: 3, title: "React", done: false },
];
```
Without mutating `tasks`:
1. Toggle `done` for `id: 2`.
2. Delete `id: 1`.

<details markdown="1">
<summary>Show Solution</summary>

```javascript
const toggled = tasks.map((t) =>
  t.id === 2 ? { ...t, done: !t.done } : t
);

const deleted = tasks.filter((t) => t.id !== 1);

console.log(toggled);
console.log(deleted);
console.log("Original untouched:", tasks);
```

</details>

---

## Problem 2: Shopping Cart Total (`.reduce()`)
Calculate the total price of all items in `cart`:
```javascript
const cart = [
  { name: "Notebook", price: 120, qty: 3 },
  { name: "Pen", price: 25, qty: 4 },
];
```

<details markdown="1">
<summary>Show Solution</summary>

```javascript
const total = cart.reduce((sum, item) => sum + item.price * item.qty, 0);
console.log(total); // 460
```

</details>

---

## Problem 3: Transform API Data (`.filter()` + `.map()`)
Given users from an API, return an array of **display strings** like `"Anu (anu@example.com)"` for **active users only**:
```javascript
const users = [
  { name: "Anu", email: "anu@example.com", active: true },
  { name: "Rahul", email: "rahul@example.com", active: false },
  { name: "Diya", email: "diya@example.com", active: true },
];
```

<details markdown="1">
<summary>Show Solution</summary>

```javascript
const labels = users
  .filter((u) => u.active)
  .map(({ name, email }) => `${name} (${email})`);

console.log(labels); // ["Anu (anu@example.com)", "Diya (diya@example.com)"]
```

</details>

---

## Problem 4: Safe Reading (`?.` + `??` + Destructuring)
Write a function `getCity(user)` that safely returns `user.profile.city`, or `"Unknown"` if `profile` or `city` is missing.

<details markdown="1">
<summary>Show Solution</summary>

```javascript
const getCity = (user) => user?.profile?.city ?? "Unknown";

console.log(getCity({ profile: { city: "Kochi" } })); // "Kochi"
console.log(getCity({}));                              // "Unknown"
console.log(getCity(null));                            // "Unknown"
```

</details>

---

## Problem 5: Reusable Async `apiGet(url)` Helper
Write an `async` helper `apiGet(url)` that calls `fetch(url)`, throws a clear `Error` when `!res.ok`, and returns the parsed JSON.

<details markdown="1">
<summary>Show Solution</summary>

```javascript
async function apiGet(url) {
  const res = await fetch(url);
  if (!res.ok) {
    throw new Error(`Request failed with status ${res.status}`);
  }
  return await res.json();
}

// Test with your running FastAPI app:
apiGet("http://127.0.0.1:8000/tasks")
  .then((data) => console.log(data))
  .catch((err) => console.error(err.message));
```

</details>
