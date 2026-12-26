---
layout: page
title: Async JS & Fetch API
permalink: /javascript/async-js-and-fetch/
nav_order: 7
---

# Async JavaScript (`async` / `await`) & `fetch()`

Talking to a backend API (like your **FastAPI** server) takes time over the network. JavaScript handles this **asynchronously** so the page stays responsive while waiting.

## 1. `async` / `await` with `try` / `catch`

Always check **`response.ok`** — `fetch()` does **NOT** throw an error on `404` or `500` responses!

```javascript
const API_URL = "http://127.0.0.1:8000";

async function loadTasks() {
  try {
    const res = await fetch(`${API_URL}/tasks`);
    if (!res.ok) {
      throw new Error(`Request failed: ${res.status}`);
    }
    const tasks = await res.json();
    console.log("Tasks:", tasks);
  } catch (err) {
    console.error("Error loading tasks:", err.message);
  }
}

loadTasks();
```

## 2. Sending JSON (`POST` Request)

```javascript
async function createTask(title) {
  const res = await fetch(`${API_URL}/tasks`, {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ title, done: false }),
  });

  if (!res.ok) {
    throw new Error(`Failed to create task: ${res.status}`);
  }
  return await res.json();
}
```

## 3. Passing a JWT Token (Protected FastAPI Routes)

```javascript
async function fetchMyProfile(token) {
  const res = await fetch(`${API_URL}/auth/me`, {
    headers: { Authorization: `Bearer ${token}` },
  });
  if (!res.ok) {
    throw new Error("Unauthorized");
  }
  return await res.json();
}
```

## Run & Test

1. Start your FastAPI Tasks API (with **CORS enabled** for `http://127.0.0.1:5500` — see [Project Structure & CORS]({{ '/fastapi/project-structure-and-cors/' | relative_url }})):
   ```bash
   fastapi dev main.py
   ```
2. Run the script with Node.js 18+ (built-in `fetch`!):
   ```bash
   node fetch-demo.js
   ```
   Or paste `loadTasks()` into the **DevTools Console** on your Live Server page.
