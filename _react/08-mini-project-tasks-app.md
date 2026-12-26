---
layout: page
title: "Mini Project: Tasks App"
permalink: /react/mini-project-tasks-app/
nav_order: 9
---

# Mini Project: Full-Stack Tasks App (React + FastAPI)

Let's connect a clean, multi-component **React** frontend directly to your **FastAPI** `/tasks` endpoint — complete with **create, toggle, delete, live search, status filter, and pagination**!

## Folder Structure

```text
tasks-ui/src/
├── api.js              # All fetch() calls in one place
├── TaskForm.jsx        # Controlled form to add a task
├── TaskItem.jsx        # Single task row with toggle & delete
└── App.jsx             # State, search, filter, pagination & layout
```

## 1. `src/api.js`

```javascript
const API_URL = "http://127.0.0.1:8000";

export async function fetchTasks({ page = 1, pageSize = 5, search = "", done = "" }) {
  const params = new URLSearchParams({ page, page_size: pageSize });
  if (search.trim()) params.set("search", search.trim());
  if (done !== "") params.set("done", done);

  const res = await fetch(`${API_URL}/tasks?${params}`);
  if (!res.ok) throw new Error(`HTTP ${res.status}`);
  return await res.json(); // Expects { items, total, page, total_pages, has_next, has_prev }
}

export async function createTask(title) {
  const res = await fetch(`${API_URL}/tasks`, {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ title, done: false }),
  });
  if (!res.ok) throw new Error(`HTTP ${res.status}`);
  return await res.json();
}

export async function toggleTask(id, done) {
  const res = await fetch(`${API_URL}/tasks/${id}`, {
    method: "PATCH",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ done }),
  });
  if (!res.ok) throw new Error(`HTTP ${res.status}`);
  return await res.json();
}

export async function deleteTask(id) {
  const res = await fetch(`${API_URL}/tasks/${id}`, { method: "DELETE" });
  if (!res.ok) throw new Error(`HTTP ${res.status}`);
}
```

## 2. `src/TaskForm.jsx`

{% raw %}
```jsx
import { useState } from "react";

export default function TaskForm({ onAdd }) {
  const [title, setTitle] = useState("");

  async function handleSubmit(e) {
    e.preventDefault();
    const cleaned = title.trim();
    if (cleaned.length < 2) return;
    await onAdd(cleaned);
    setTitle("");
  }

  return (
    <form onSubmit={handleSubmit} style={{ display: "flex", gap: "0.5rem", marginBottom: "1rem" }}>
      <input
        type="text"
        value={title}
        onChange={(e) => setTitle(e.target.value)}
        placeholder="New task..."
        minLength={2}
        required
        style={{ flex: 1, padding: "0.55rem" }}
      />
      <button type="submit">Add</button>
    </form>
  );
}
```
{% endraw %}

## 3. `src/TaskItem.jsx`

{% raw %}
```jsx
export default function TaskItem({ task, onToggle, onDelete }) {
  return (
    <li style={{ display: "flex", justifyContent: "space-between", alignItems: "center", padding: "0.6rem 0", borderBottom: "1px solid #e5e7eb" }}>
      <label style={{ display: "flex", gap: "0.5rem", alignItems: "center", cursor: "pointer" }}>
        <input
          type="checkbox"
          checked={task.done}
          onChange={() => onToggle(task.id, !task.done)}
        />
        <span style={{ textDecoration: task.done ? "line-through" : "none" }}>
          {task.title}
        </span>
      </label>
      <button onClick={() => onDelete(task.id)}>Delete</button>
    </li>
  );
}
```
{% endraw %}

## 4. `src/App.jsx`

{% raw %}
```jsx
import { useEffect, useState } from "react";
import { createTask, deleteTask, fetchTasks, toggleTask } from "./api";
import TaskForm from "./TaskForm";
import TaskItem from "./TaskItem";

export default function App() {
  const [pageData, setPageData] = useState({ items: [], page: 1, total_pages: 1, has_next: false, has_prev: false });
  const [page, setPage] = useState(1);
  const [search, setSearch] = useState("");
  const [doneFilter, setDoneFilter] = useState("");
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState("");
  const [reloadKey, setReloadKey] = useState(0);

  useEffect(() => {
    let active = true;

    async function load() {
      setLoading(true);
      setError("");
      try {
        const data = await fetchTasks({ page, pageSize: 5, search, done: doneFilter });
        if (active) setPageData(data);
      } catch (err) {
        if (active) setError(err.message);
      } finally {
        if (active) setLoading(false);
      }
    }

    load();
    return () => {
      active = false;
    };
  }, [page, search, doneFilter, reloadKey]);

  async function handleAdd(title) {
    await createTask(title);
    setPage(1);
    setReloadKey((k) => k + 1);
  }

  async function handleToggle(id, done) {
    await toggleTask(id, done);
    setReloadKey((k) => k + 1);
  }

  async function handleDelete(id) {
    await deleteTask(id);
    setReloadKey((k) => k + 1);
  }

  return (
    <main style={{ maxWidth: "560px", margin: "2.5rem auto", padding: "0 1rem", fontFamily: "system-ui" }}>
      <h1>Full-Stack Tasks</h1>
      <TaskForm onAdd={handleAdd} />

      <div style={{ display: "flex", gap: "0.5rem", marginBottom: "1rem" }}>
        <input
          type="search"
          placeholder="Search tasks..."
          value={search}
          onChange={(e) => {
            setSearch(e.target.value);
            setPage(1);
          }}
          style={{ flex: 1, padding: "0.5rem" }}
        />
        <select
          value={doneFilter}
          onChange={(e) => {
            setDoneFilter(e.target.value);
            setPage(1);
          }}
        >
          <option value="">All</option>
          <option value="false">Pending</option>
          <option value="true">Done</option>
        </select>
      </div>

      {loading && <p>Loading...</p>}
      {error && <p style={{ color: "#dc2626" }}>Error: {error}</p>}

      {!loading && !error && pageData.items.length === 0 && <p>No tasks found.</p>}

      <ul style={{ listStyle: "none", padding: 0 }}>
        {pageData.items.map((task) => (
          <TaskItem key={task.id} task={task} onToggle={handleToggle} onDelete={handleDelete} />
        ))}
      </ul>

      <div style={{ display: "flex", justifyContent: "space-between", alignItems: "center", marginTop: "1rem" }}>
        <button disabled={!pageData.has_prev} onClick={() => setPage((p) => p - 1)}>Prev</button>
        <span>Page {pageData.page} of {pageData.total_pages}</span>
        <button disabled={!pageData.has_next} onClick={() => setPage((p) => p + 1)}>Next</button>
      </div>
    </main>
  );
}
```
{% endraw %}

## Run & Test Both Servers Together

**Terminal 1 — FastAPI backend** (using the paginated endpoint from [Pagination, Search & Filtering]({{ '/fastapi/pagination-search-filter/' | relative_url }}) with CORS allowing `http://localhost:5173`):

```bash
fastapi dev main.py
```

**Terminal 2 — React frontend:**

```bash
npm run dev
```

Open **http://localhost:5173** and test adding tasks, searching, filtering **Pending / Done**, and paging with **Prev / Next**!
