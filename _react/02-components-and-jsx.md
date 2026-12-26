---
layout: page
title: Components & JSX
permalink: /react/components-and-jsx/
nav_order: 3
---

# Components & JSX

A **component** is simply a JavaScript function (starting with a **Capital Letter**) that returns **JSX** (HTML-like markup inside JavaScript).

```jsx
function Header() {
  return (
    <header>
      <h1>LPM Tasks</h1>
    </header>
  );
}

export default function App() {
  const userName = "Anu";

  return (
    <>
      <Header />
      <main className="container">
        <p>Welcome back, {userName}!</p>
        <label htmlFor="task">New Task</label>
        <input id="task" type="text" />
      </main>
    </>
  );
}
```

## The 5 Rules of JSX

| Rule | Wrong ❌ | Right ✅ |
|:-----|:---------|:---------|
| **Component names start with a capital letter** | `function header()` | `function Header()` |
| **Return one parent element** (or Fragment `<>...</>`) | `<h1>A</h1><p>B</p>` | `<><h1>A</h1><p>B</p></>` |
| **Use `className` and `htmlFor`** | `class="btn"`, `for="name"` | `className="btn"`, `htmlFor="name"` |
| **Close all tags** | `<input>`, `<br>`, `<img src="x">` | `<input />`, `<br />`, `<img src="x" />` |
| **Use `{}` for JavaScript expressions** | `<p>2 + 2</p>` | `<p>{2 + 2}</p>` |

Best practice
{: .label .label-green }
Split reusable UI pieces into their own files (for example `src/components/Header.jsx`) and import them with ES Modules (`import Header from "./components/Header";`).

## Run & Test

Paste into `src/App.jsx` and run (if not already running):

```bash
npm run dev
```

Open **http://localhost:5173** and edit `userName` to watch instant hot-reload!
