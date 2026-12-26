---
layout: page
title: Routing (react-router)
permalink: /react/react-router/
nav_order: 7
---

# Client-Side Routing with React Router

Single-Page Applications (SPAs) switch between pages (like `/`, `/login`, `/tasks/5`) **instantly without reloading the browser** using **React Router**.

## 1. Install `react-router`

```bash
npm install react-router
```

## 2. Basic Multi-Page Setup (`src/App.jsx`)

{% raw %}
```jsx
import { BrowserRouter, Link, Route, Routes, useNavigate, useParams } from "react-router";

function Navbar() {
  return (
    <nav style={{ display: "flex", gap: "1rem", padding: "1rem", borderBottom: "1px solid #e5e7eb" }}>
      <Link to="/">Home</Link>
      <Link to="/tasks/1">Task #1</Link>
      <Link to="/login">Login</Link>
    </nav>
  );
}

function Home() {
  const navigate = useNavigate();
  return (
    <div>
      <h1>Home</h1>
      <button onClick={() => navigate("/tasks/42")}>Open Task #42</button>
    </div>
  );
}

function TaskDetail() {
  const { id } = useParams(); // Reads :id from /tasks/:id
  return <h1>Viewing Task #{id}</h1>;
}

function Login() {
  return <h1>Login Page</h1>;
}

export default function App() {
  return (
    <BrowserRouter>
      <Navbar />
      <main style={{ padding: "1.5rem" }}>
        <Routes>
          <Route path="/" element={<Home />} />
          <Route path="/tasks/:id" element={<TaskDetail />} />
          <Route path="/login" element={<Login />} />
          <Route path="*" element={<h1>404 — Page Not Found</h1>} />
        </Routes>
      </main>
    </BrowserRouter>
  );
}
```
{% endraw %}

### Key Hooks & Components

| API | Purpose |
|:----|:--------|
| `<Link to="/login">` | Navigates without full page reload (use instead of `<a href>`) |
| `useParams()` | Reads dynamic URL segments like `:id` |
| `useNavigate()` | Redirects in code (e.g., redirect to `/` after successful login) |
| `<Route path="*">` | Catch-all 404 fallback page |

## Run & Test

```bash
npm run dev
```

Open **http://localhost:5173**, click **Task #1**, click **Open Task #42**, and try visiting `/does-not-exist` to see the 404 route.
