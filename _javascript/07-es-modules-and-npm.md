---
layout: page
title: ES Modules & npm
permalink: /javascript/es-modules-and-npm/
nav_order: 8
---

# ES Modules (`import` / `export`) & `npm`

React apps split every component and API helper into its own file using **ES Modules** and install libraries using **`npm`**.

## 1. Named Exports vs Default Export

`math.js`:

```javascript
// Named exports (can have many per file)
export const add = (a, b) => a + b;
export const PI = 3.14159;

// Default export (at most one per file)
export default function multiply(a, b) {
  return a * b;
}
```

`app.js`:

```javascript
// Default export can use any name; named exports MUST match inside { }
import multiply, { add, PI } from "./math.js";

console.log(add(2, 3));      // 5
console.log(multiply(4, 5)); // 20
console.log(PI);             // 3.14159
```

*In React, this is literally:* `import React, { useState, useEffect } from "react";`

### Running ES Modules

* **In the browser:** `<script type="module" src="app.js"></script>` (requires Live Server, not `file://`).
* **In Node.js:** Add `"type": "module"` inside `package.json` and run `node app.js`.

---

## 2. Understanding `npm` & `package.json`

`npm` is to JavaScript what **`pip`** is to Python:

| Python | JavaScript (Node.js) |
|:-------|:---------------------|
| `pip` | `npm` |
| `requirements.txt` | `package.json` |
| `.venv/` | `node_modules/` (always add to `.gitignore`!) |
| `pip install fastapi` | `npm install axios` |
| `fastapi dev main.py` | `npm run dev` |

## 3. Run & Test

```bash
mkdir js-modules-demo
cd js-modules-demo
npm init -y
```

Add `"type": "module"` to `package.json`, create `math.js` and `app.js`, then run:

```bash
node app.js
```

Once comfortable here, you are ready to scaffold your first React app with Vite (`npm create vite@latest my-react-app -- --template react`)!
