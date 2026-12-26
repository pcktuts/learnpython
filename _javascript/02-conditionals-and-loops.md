---
layout: page
title: Conditionals & Loops
permalink: /javascript/conditionals-and-loops/
nav_order: 3
---

# Conditionals, Ternary & Short-Circuiting

In React JSX, you **cannot** write a regular `if / else` statement directly inside markup — instead, you use **ternary operators** and **`&&` short-circuiting** constantly!

## Standard `if / else`

```javascript
const score = 78;

if (score >= 90) {
  console.log("Grade A");
} else if (score >= 60) {
  console.log("Pass");
} else {
  console.log("Try again");
}
```

## Ternary Operator (`condition ? whenTrue : whenFalse`)

```javascript
const isLoggedIn = true;
const label = isLoggedIn ? "Logout" : "Login";

console.log(label); // "Logout"
```

*In React, this looks like:* `{isLoggedIn ? <Dashboard /> : <LoginPage />}`

## Short-Circuit Rendering (`&&` and `??`)

* **`&&`:** Returns the right side **only if** the left side is truthy.
* **`??` (Nullish Coalescing):** Uses fallback **only if** the left side is `null` or `undefined` (safer than `||` when `0` or `""` is valid!).

```javascript
const isAdmin = true;
const message = isAdmin && "Show Admin Panel";
console.log(message); // "Show Admin Panel"

const count = 0;
console.log(count || 10); // 10  (oops! 0 treated as falsy)
console.log(count ?? 10); // 0   (keeps valid 0!)
```

Warning
{: .label .label-red }
In React, be careful with `count && <Badge />` when `count` is `0` — React will literally render the number `0` on screen! Write `count > 0 && <Badge />` instead.

---

## Clean Loops (`for...of`)

```javascript
const courses = ["HTML", "CSS", "JavaScript", "React"];

for (const course of courses) {
  console.log(course);
}
```

*(When transforming arrays into UI lists in React, we use `.map()` instead of `for` loops!)*

## Run & Test

Save as `conditionals.js` and run:

```bash
node conditionals.js
```
