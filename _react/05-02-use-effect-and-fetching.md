---
layout: page
title: useEffect & Fetching APIs
permalink: /react/use-effect-and-fetching/
nav_order: 2
parent: State (useState)
---

# `useEffect` & Fetching Data from FastAPI

Use **`useEffect`** to synchronize React with something **outside React** — most commonly loading data from your **FastAPI** backend when a component mounts or when a search/page value changes.

## Dependency Array Cheat Sheet

| Syntax | When It Runs |
|:-------|:-------------|
| `useEffect(() => { ... }, [])` | **Once** when the component first appears |
| `useEffect(() => { ... }, [search, page])` | On mount **and whenever `search` or `page` changes** |
| `useEffect(() => { ... })` *(no array)* | After **every** render (usually a bug — avoid!) |

## Fetching `/tasks` with Loading & Error States

{% raw %}
```jsx
import { useEffect, useState } from "react";

const API_URL = "http://127.0.0.1:8000";

export default function TaskList() {
  const [tasks, setTasks] = useState([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState("");

  useEffect(() => {
    const controller = new AbortController(); // Cleanup cancels stale requests

    async function loadTasks() {
      try {
        const res = await fetch(`${API_URL}/tasks`, { signal: controller.signal });
        if (!res.ok) throw new Error(`HTTP ${res.status}`);
        const data = await res.json();
        setTasks(Array.isArray(data) ? data : data.items);
      } catch (err) {
        if (err.name !== "AbortError") {
          setError(err.message);
        }
      } finally {
        setLoading(false);
      }
    }

    loadTasks();
    return () => controller.abort(); // Cleanup!
  }, []);

  if (loading) return <p>Loading tasks...</p>;
  if (error) return <p style={{ color: "red" }}>Error: {error}</p>;
  if (tasks.length === 0) return <p>No tasks found.</p>;

  return (
    <ul>
      {tasks.map((task) => (
        <li key={task.id}>{task.title}</li>
      ))}
    </ul>
  );
}
```
{% endraw %}

Warning
{: .label .label-red }
Never mark the `useEffect` callback itself as `async` (`useEffect(async () => ...)`). Always define an `async` function **inside** the effect and call it!

## Run & Test
1. Start FastAPI with **CORS enabled** for `http://localhost:5173`:
   ```bash
   fastapi dev main.py
   ```
2. Start React:
   ```bash
   npm run dev
   ```
3. Open **http://localhost:5173** and watch your PostgreSQL tasks render!
