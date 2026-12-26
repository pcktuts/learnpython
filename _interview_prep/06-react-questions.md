---
layout: page
title: React Questions
permalink: /interview-prep/react/
nav_order: 7
---

# React Interview Questions

---

### 1. What is the Virtual DOM and why does React use it?
<details markdown="1">
<summary>Show Answer</summary>

React keeps a lightweight in-memory tree describing the UI (**Virtual DOM**). When state changes, it compares the new tree with the previous one (**reconciliation / diffing**) and updates only the minimal real DOM nodes that actually changed.

</details>

### 2. Props vs State?
<details markdown="1">
<summary>Show Answer</summary>

* **Props**: read-only inputs passed **from parent to child** (like function parameters).
* **State**: mutable-via-setter data owned **inside** a component (`useState`) that triggers a re-render when updated.

</details>

### 3. Why must you NEVER mutate state directly (e.g., `tasks.push(x)`)?
<details markdown="1">
<summary>Show Answer</summary>

React checks state equality using **reference comparison** (`Object.is`). Mutating an array/object keeps the same reference, so React assumes nothing changed and **skips re-rendering**. Always create a new copy (`setTasks([...tasks, x])`).

</details>

### 4. Why is the `key` prop important in `.map()` lists, and why avoid array index?
<details markdown="1">
<summary>Show Answer</summary>

`key` helps React match list items across renders. Using array **index** breaks when items are inserted, deleted, or reordered — React can reuse the wrong DOM node/input state. Always use a stable unique ID (`task.id`).

</details>

### 5. Explain the `useEffect` dependency array & cleanup function.
<details markdown="1">
<summary>Show Answer</summary>

* **`[]`**: runs **once** on mount.
* **`[search, page]`**: runs on mount and whenever `search` or `page` changes.
* **No array**: runs after **every** render (usually a bug!).
* **Returned cleanup function**: runs before re-running the effect or unmounting (used to cancel `fetch` with `AbortController`, clear timers, remove event listeners).

</details>

### 6. Why does React say `setCount(count + 1)` twice only increments by 1?
<details markdown="1">
<summary>Show Answer</summary>

State updates are **batched** and both calls read the same stale `count` snapshot from that render. Use the **updater function**: `setCount((prev) => prev + 1)` twice to reliably increment by 2!

</details>

### 7. Controlled vs Uncontrolled inputs?
<details markdown="1">
<summary>Show Answer</summary>

* **Controlled**: React state drives the input (`value={email}` + `onChange`) — easy validation, resetting, and instant filtering.
* **Uncontrolled**: the DOM holds the value internally (read via `useRef` or `FormData` on submit).

</details>

### 8. What is "lifting state up"?
<details markdown="1">
<summary>Show Answer</summary>

Moving shared state into the **closest common parent** of sibling components that need it, then passing the value and setter functions down via props (e.g., `JobsPage` owning filters shared by `JobFilters` and `JobCard` list).

</details>

### 9. What is prop drilling, and how does Context API solve it?
<details markdown="1">
<summary>Show Answer</summary>

**Prop drilling** is passing props through 4–5 intermediate components that don't use them just to reach a deeply nested child. **Context API** (`createContext` + `useContext`) lets global values like `AuthContext` (`user`, `token`, `logout`) be read directly anywhere inside the provider.

</details>

### 10. Why do `useEffect` infinite loops happen?
<details markdown="1">
<summary>Show Answer</summary>

Usually updating state that is **also inside the dependency array** (or putting a freshly created `{}`/`[]` object in deps every render). Fix by narrowing dependencies or using a primitive value.

</details>

### 11. What do `useMemo` and `useCallback` do (and when NOT to use them)?
<details markdown="1">
<summary>Show Answer</summary>

* **`useMemo`**: caches an expensive computed **value** between renders.
* **`useCallback`**: caches a **function reference** (useful when passed to memoized children or `useEffect` deps).
* Don't wrap everything blindly — premature memoization adds complexity without noticeable speedups on simple UIs.

</details>

### 12. Why does `{tasks.length && <List />}` print `0` on screen?
<details markdown="1">
<summary>Show Answer</summary>

In JavaScript, `0 && <List />` evaluates to `0`, and React **renders numbers**. Always write a boolean check: `{tasks.length > 0 && <List />}`.

</details>
