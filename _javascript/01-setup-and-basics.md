---
layout: page
title: Variables, Types & Console
permalink: /javascript/setup-and-basics/
nav_order: 2
---

# Variables, Types & Template Literals

## `const` vs `let` (Skip `var`)

```javascript
const appName = "LPM Tutorials"; // Cannot be reassigned (default choice!)
let count = 0;                   // Can be reassigned later
count = count + 1;

console.log(appName, count);
```

Best practice
{: .label .label-green }
Use **`const`** by default. Only switch to **`let`** when you genuinely need to reassign the variable. Avoid legacy `var` — it has confusing scoping bugs.

*(Note: `const` prevents reassigning the variable itself, NOT modifying items inside an object or array — we'll cover **immutable updates** soon for React!)*

---

## Common Data Types

```javascript
const name = "Anu";          // string
const age = 21;              // number (integers and decimals)
const isEnrolled = true;     // boolean
let score;                   // undefined (not assigned yet)
const middleName = null;     // null (intentionally empty)

console.log(typeof name);       // "string"
console.log(typeof age);        // "number"
console.log(typeof isEnrolled); // "boolean"
```

## Template Literals (Backticks)

Use backticks (`` ` ``) and `${}` instead of string concatenation with `+`:

```javascript
const user = "Anu";
const tasks = 3;

console.log(`Hello ${user}, you have ${tasks} pending tasks.`);
```

Output
{: .label .label-green }
```text
Hello Anu, you have 3 pending tasks.
```

---

## Strict Equality (`===`) vs Loose (`==`)

Always use **`===`** and **`!==`** (checks both **value and type**):

```javascript
console.log(5 === 5);    // true
console.log(5 === "5");  // false  (GOOD — safe!)
console.log(5 == "5");   // true   (AVOID — surprising coercion!)
```

## Truthy & Falsy Values (Used Everywhere in React!)

Only these values are **falsy** (behave like `false` in conditions):
`false`, `0`, `""` (empty string), `null`, `undefined`, `NaN`.

Everything else — including `[]` (empty array) and `{}` (empty object) — is **truthy**!

---

## Run & Test

Save as `basics.js` and run with Node.js (or paste directly into your browser DevTools Console):

```bash
node basics.js
```
