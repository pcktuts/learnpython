---
layout: page
title: Console & JS Tips
permalink: /devtools/console-and-debugging/
nav_order: 3
---

# Console Tab: Errors, Logs & Live JS

The **Console** shows uncaught JavaScript errors, React warnings (like missing `key` props!), network failures, and lets you execute JavaScript live against the open page.

## Better Console Methods (Beyond `console.log`)

```javascript
const tasks = [
  { id: 1, title: "Learn DevTools", done: true },
  { id: 2, title: "Fix CORS bug", done: false },
];

console.table(tasks);              // Clean spreadsheet-style table!
console.warn("Token expiring");    // Yellow warning
console.error("Failed to fetch");  // Red error with stack trace
console.log({ tasks });            // Shorthand labels variable name automatically
```

## Pro Console Shortcuts

| Shortcut | What It Does |
|:---------|:-------------|
| **`$0`** | References the **currently selected element** in the Elements tab! |
| **`$_`** | Result of the last expression you ran |
| **`clear()`** or `Ctrl + L` | Clears console clutter |
| **Preserve log** checkbox | Keeps logs/errors visible even when a form reloads or navigates! |

## Test Your FastAPI Backend Straight from Console

```javascript
await fetch("http://127.0.0.1:8000/health").then((r) => r.json());
```

## Reading Error Messages Fast
When you see red text like `Uncaught TypeError: Cannot read properties of undefined (reading 'map')`:
1. Look at the **right side** for the exact filename & line number (e.g., `JobsPage.jsx:42`).
2. Click it to jump straight to that line in **Sources**.
3. Check which variable was `undefined` right before `.map()`.
