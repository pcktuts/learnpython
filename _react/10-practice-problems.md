---
layout: page
title: Practice Problems
permalink: /react/practice-problems/
nav_order: 11
---

# Practice Problems (React)

Paste any solution into `src/App.jsx` and run `npm run dev` (**http://localhost:5173**) to test it live.

---

## Problem 1: Counter with Custom Step
Build a counter with a numeric `step` input (default `1`) and **+**, **−**, and **Reset** buttons.

<details markdown="1">
<summary>Show Solution</summary>

{% raw %}
```jsx
import { useState } from "react";

export default function App() {
  const [count, setCount] = useState(0);
  const [step, setStep] = useState(1);

  return (
    <div style={{ padding: "2rem" }}>
      <h2>Count: {count}</h2>
      <label>
        Step:{" "}
        <input
          type="number"
          value={step}
          onChange={(e) => setStep(Number(e.target.value) || 1)}
          style={{ width: "60px" }}
        />
      </label>
      <div style={{ display: "flex", gap: "0.5rem", marginTop: "1rem" }}>
        <button onClick={() => setCount((c) => c + step)}>+{step}</button>
        <button onClick={() => setCount((c) => c - step)}>-{step}</button>
        <button onClick={() => setCount(0)}>Reset</button>
      </div>
    </div>
  );
}
```
{% endraw %}

</details>

---

## Problem 2: Live Course Search Filter
Filter `["Python", "PostgreSQL", "HTML", "CSS", "JavaScript", "React", "FastAPI"]` live as the user types (case-insensitive). Show `"No matching courses."` if empty.

<details markdown="1">
<summary>Show Solution</summary>

{% raw %}
```jsx
import { useState } from "react";

const COURSES = ["Python", "PostgreSQL", "HTML", "CSS", "JavaScript", "React", "FastAPI"];

export default function App() {
  const [query, setQuery] = useState("");
  const filtered = COURSES.filter((c) =>
    c.toLowerCase().includes(query.trim().toLowerCase())
  );

  return (
    <div style={{ padding: "2rem" }}>
      <input
        type="search"
        placeholder="Search courses..."
        value={query}
        onChange={(e) => setQuery(e.target.value)}
      />
      {filtered.length === 0 ? (
        <p>No matching courses.</p>
      ) : (
        <ul>
          {filtered.map((course) => (
            <li key={course}>{course}</li>
          ))}
        </ul>
      )}
    </div>
  );
}
```
{% endraw %}

</details>

---

## Problem 3: Toggleable FAQ Accordion
Render 3 FAQ items where clicking a question toggles showing/hiding its answer (only one open at a time).

<details markdown="1">
<summary>Show Solution</summary>

{% raw %}
```jsx
import { useState } from "react";

const FAQS = [
  { id: 1, q: "What is JSX?", a: "Syntax that lets you write HTML-like UI inside JavaScript." },
  { id: 2, q: "What is state?", a: "Component memory that triggers a re-render when updated." },
  { id: 3, q: "What is a prop?", a: "Read-only input passed from parent to child component." },
];

export default function App() {
  const [openId, setOpenId] = useState(null);

  return (
    <div style={{ padding: "2rem", maxWidth: "480px" }}>
      {FAQS.map((item) => (
        <div key={item.id} style={{ borderBottom: "1px solid #e5e7eb", padding: "0.75rem 0" }}>
          <button
            onClick={() => setOpenId(openId === item.id ? null : item.id)}
            style={{ fontWeight: 600, background: "none", border: "none", cursor: "pointer" }}
          >
            {item.q}
          </button>
          {openId === item.id && <p style={{ margin: "0.5rem 0 0" }}>{item.a}</p>}
        </div>
      ))}
    </div>
  );
}
```
{% endraw %}

</details>

---

## Problem 4: Character Counter Textarea
Build a textarea limited to `140` characters that displays remaining characters and disables the **Post** button when empty or over the limit.

<details markdown="1">
<summary>Show Solution</summary>

{% raw %}
```jsx
import { useState } from "react";

const MAX = 140;

export default function App() {
  const [text, setText] = useState("");
  const remaining = MAX - text.length;

  return (
    <div style={{ padding: "2rem", maxWidth: "400px" }}>
      <textarea
        rows={4}
        value={text}
        onChange={(e) => setText(e.target.value)}
        placeholder="Write a short update..."
        style={{ width: "100%" }}
      />
      <p style={{ color: remaining < 0 ? "#dc2626" : "#4b5563" }}>
        {remaining} characters left
      </p>
      <button disabled={text.trim().length === 0 || remaining < 0}>
        Post
      </button>
    </div>
  );
}
```
{% endraw %}

</details>

---

## Problem 5: Fetch & Refresh Button
Fetch tasks from `http://127.0.0.1:8000/tasks` on mount and add a **Refresh** button that re-fetches with `loading` and `error` states.

<details markdown="1">
<summary>Show Solution</summary>

{% raw %}
```jsx
import { useEffect, useState } from "react";

export default function App() {
  const [tasks, setTasks] = useState([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState("");
  const [refresh, setRefresh] = useState(0);

  useEffect(() => {
    async function load() {
      setLoading(true);
      setError("");
      try {
        const res = await fetch("http://127.0.0.1:8000/tasks");
        if (!res.ok) throw new Error(`HTTP ${res.status}`);
        const data = await res.json();
        setTasks(Array.isArray(data) ? data : data.items);
      } catch (err) {
        setError(err.message);
      } finally {
        setLoading(false);
      }
    }
    load();
  }, [refresh]);

  return (
    <div style={{ padding: "2rem" }}>
      <button onClick={() => setRefresh((r) => r + 1)}>Refresh</button>
      {loading && <p>Loading...</p>}
      {error && <p style={{ color: "#dc2626" }}>{error}</p>}
      <ul>
        {tasks.map((t) => (
          <li key={t.id}>{t.title}</li>
        ))}
      </ul>
    </div>
  );
}
```
{% endraw %}

</details>
