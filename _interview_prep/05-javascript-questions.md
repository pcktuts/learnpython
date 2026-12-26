---
layout: page
title: JavaScript Questions
permalink: /interview-prep/javascript/
nav_order: 6
---

# JavaScript Interview Questions

---

### 1. `var` vs `let` vs `const`?
<details markdown="1">
<summary>Show Answer</summary>

* **`var`**: function-scoped, hoisted with `undefined`, allows redeclaration (avoid!).
* **`let`**: block-scoped (`{}`), allows reassignment, Temporal Dead Zone (TDZ) before declaration.
* **`const`**: block-scoped, cannot be reassigned (default choice! Note: object/array contents can still be mutated unless copied/frozen).

</details>

### 2. `==` vs `===`?
<details markdown="1">
<summary>Show Answer</summary>

* **`==`** does type coercion (`5 == "5"` → `true`, `null == undefined` → `true`).
* **`===`** checks **both value and type** (`5 === "5"` → `false`). Always prefer `===` and `!==`.

</details>

### 3. What is a closure? Give a practical use case.
<details markdown="1">
<summary>Show Answer</summary>

A function bundled with access to variables from its outer lexical scope even after the outer function has returned. Practical uses: React event handlers reading state, private counters, debouncing, and custom factories.

```javascript
const makeCounter = () => {
  let count = 0;
  return () => ++count;
};
const next = makeCounter();
next(); // 1
next(); // 2
```

</details>

### 4. What is hoisting?
<details markdown="1">
<summary>Show Answer</summary>

During creation phase, JavaScript registers declarations in memory before execution:
* **Function declarations** are hoisted completely (callable before definition).
* **`var`** is hoisted as `undefined`.
* **`let`/`const`** are hoisted into the **Temporal Dead Zone** (`ReferenceError` if accessed early).

</details>

### 5. Explain the Event Loop (`call stack`, `microtasks`, `macrotasks`).
<details markdown="1">
<summary>Show Answer</summary>

JavaScript is single-threaded. Synchronous code runs on the **call stack**. Async callbacks wait in queues:
* **Microtask queue** (`Promise.then`, `async/await` continuations) — runs **immediately after** the stack clears.
* **Macrotask queue** (`setTimeout`, DOM events) — runs **after** microtasks drain.

Output order of: `console.log(1); setTimeout(() => console.log(2), 0); Promise.resolve().then(() => console.log(3)); console.log(4);` → **`1, 4, 3, 2`**.

</details>

### 6. `map()` vs `filter()` vs `forEach()` vs `reduce()`?
<details markdown="1">
<summary>Show Answer</summary>

* **`.map()`**: returns a **new array** of transformed items (same length).
* **`.filter()`**: returns a **new array** of matching items.
* **`.reduce()`**: folds an array into a **single value** (sum, grouped object).
* **`.forEach()`**: runs side effects, returns **`undefined`** (not chainable).

</details>

### 7. `null` vs `undefined`?
<details markdown="1">
<summary>Show Answer</summary>

* **`undefined`**: variable declared but not assigned yet / missing object property.
* **`null`**: intentional absence of a value set by the programmer.

</details>

### 8. `||` vs `??` (Nullish Coalescing)?
<details markdown="1">
<summary>Show Answer</summary>

* **`||`** falls back on **any falsy** value (`0`, `""`, `false`, `null`, `undefined`).
* **`??`** falls back **only** on `null` or `undefined` — safer when `0` or `""` is valid (`0 ?? 10` → `0`).

</details>

### 9. What does `fetch()` do on a `404` or `500` status code?
<details markdown="1">
<summary>Show Answer</summary>

`fetch()` **resolves** (does NOT throw!) on HTTP error statuses like `404` or `500` — it only rejects on network failures. Always check `if (!res.ok) throw new Error(...)`.

</details>

### 10. Explain debouncing vs throttling.
<details markdown="1">
<summary>Show Answer</summary>

* **Debouncing**: waits until the user **stops** firing events for `N` ms before running once (perfect for **search inputs** — like our `useDebounce` hook in HireTrack!).
* **Throttling**: guarantees execution **at most once** every `N` ms (great for scroll/resize events).

</details>

### 11. What is the difference between spread (`...`) and rest (`...`)?
<details markdown="1">
<summary>Show Answer</summary>

* **Spread** *expands* an array/object into elements/properties (`{ ...user, age: 22 }`).
* **Rest** *collects* remaining arguments/properties into an array/object (`const { password, ...safeUser } = user`).

</details>

### 12. Shallow copy vs deep copy in JavaScript?
<details markdown="1">
<summary>Show Answer</summary>

* **Shallow copy** (`{ ...obj }`, `[...arr]`): copies top-level only; nested objects share references.
* **Deep copy**: `structuredClone(obj)` (modern built-in!).

</details>
