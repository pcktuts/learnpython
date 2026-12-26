---
layout: page
title: "Mini Project: Tasks App"
permalink: /javascript/mini-project-tasks-frontend/
nav_order: 9
---

# Mini Project: Tasks Frontend (Connected to FastAPI)

Let's connect **HTML + CSS + Modern JavaScript** directly to your **FastAPI `/tasks` API**! This mini app uses `async`/`await`, `fetch`, `map`, `filter`, spread (`...`), and clean loading/error states — the exact mental model React uses.

## 1. `index.html`

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Tasks App</title>
  <style>
    * { box-sizing: border-box; }
    body { font-family: system-ui, sans-serif; max-width: 520px; margin: 3rem auto; padding: 0 1rem; }
    form { display: flex; gap: 0.5rem; margin-bottom: 1rem; }
    input { flex: 1; padding: 0.6rem; border: 1px solid #d1d5db; border-radius: 6px; }
    button { padding: 0.6rem 1rem; border: none; border-radius: 6px; background: #2563eb; color: #fff; cursor: pointer; }
    li { display: flex; justify-content: space-between; align-items: center; padding: 0.6rem 0; border-bottom: 1px solid #e5e7eb; }
    .done { text-decoration: line-through; color: #6b7280; }
    .error { color: #dc2626; }
    ul { list-style: none; padding: 0; }
  </style>
</head>
<body>
  <h1>My Tasks</h1>
  <form id="task-form">
    <input id="task-input" type="text" placeholder="Add a new task..." minlength="2" required>
    <button type="submit">Add</button>
  </form>
  <p id="status"></p>
  <ul id="task-list"></ul>

  <script src="app.js"></script>
</body>
</html>
```

## 2. `app.js`

```javascript
const API_URL = "http://127.0.0.1:8000";

const form = document.querySelector("#task-form");
const input = document.querySelector("#task-input");
const statusEl = document.querySelector("#status");
const listEl = document.querySelector("#task-list");

let tasks = []; // Single source of truth (just like React state!)

function render() {
  listEl.innerHTML = "";

  tasks.forEach(({ id, title, done }) => {
    const li = document.createElement("li");

    const label = document.createElement("span");
    label.textContent = title;
    if (done) label.classList.add("done");
    label.style.cursor = "pointer";
    label.addEventListener("click", () => toggleTask(id, !done));

    const delBtn = document.createElement("button");
    delBtn.textContent = "Delete";
    delBtn.style.background = "#ef4444";
    delBtn.addEventListener("click", () => deleteTask(id));

    li.append(label, delBtn);
    listEl.appendChild(li);
  });
}

async function loadTasks() {
  statusEl.textContent = "Loading...";
  statusEl.className = "";
  try {
    const res = await fetch(`${API_URL}/tasks`);
    if (!res.ok) throw new Error(`HTTP ${res.status}`);
    const data = await res.json();
    tasks = Array.isArray(data) ? data : data.items; // Works with plain or paginated API!
    statusEl.textContent = tasks.length ? "" : "No tasks yet.";
    render();
  } catch (err) {
    statusEl.textContent = `Could not load tasks: ${err.message}`;
    statusEl.className = "error";
  }
}

async function addTask(title) {
  const res = await fetch(`${API_URL}/tasks`, {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ title, done: false }),
  });
  if (!res.ok) throw new Error(`HTTP ${res.status}`);
  const created = await res.json();
  tasks = [...tasks, created]; // Immutable add
  render();
}

async function toggleTask(id, done) {
  const res = await fetch(`${API_URL}/tasks/${id}`, {
    method: "PATCH",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ done }),
  });
  if (!res.ok) throw new Error(`HTTP ${res.status}`);
  const updated = await res.json();
  tasks = tasks.map((t) => (t.id === id ? updated : t)); // Immutable update
  render();
}

async function deleteTask(id) {
  const res = await fetch(`${API_URL}/tasks/${id}`, { method: "DELETE" });
  if (!res.ok) throw new Error(`HTTP ${res.status}`);
  tasks = tasks.filter((t) => t.id !== id); // Immutable delete
  render();
}

form.addEventListener("submit", async (e) => {
  e.preventDefault();
  const title = input.value.trim();
  if (!title) return;
  try {
    await addTask(title);
    input.value = "";
    statusEl.textContent = "";
  } catch (err) {
    statusEl.textContent = `Error: ${err.message}`;
    statusEl.className = "error";
  }
});

loadTasks();
```

## 3. Run & Test Both Together
1. Start your **FastAPI** backend with CORS enabled for `http://127.0.0.1:5500`:
   ```bash
   fastapi dev main.py
   ```
2. Open `index.html` with **VS Code Live Server** (`http://127.0.0.1:5500`).
3. Add a task, click its text to toggle done, refresh the page (persisted!), and delete it!
