---
layout: page
title: Props & Lists
permalink: /react/props-and-lists/
nav_order: 4
---

# Props & Rendering Lists

**Props** let a parent component pass data into a child component — just like passing arguments to a function. **Props are read-only** (never modify them inside the child).

## 1. Passing & Destructuring Props

{% raw %}
```jsx
function TaskCard({ title, done }) {
  return (
    <article style={{ border: "1px solid #e5e7eb", padding: "1rem", borderRadius: "8px" }}>
      <h3>{title}</h3>
      <p>Status: {done ? "Completed" : "Pending"}</p>
    </article>
  );
}

export default function App() {
  return (
    <div style={{ display: "grid", gap: "0.75rem", maxWidth: "400px", padding: "2rem" }}>
      <TaskCard title="Learn JSX" done={true} />
      <TaskCard title="Master Props" done={false} />
    </div>
  );
}
```
{% endraw %}

### The Special `children` Prop

Wrap nested content inside a reusable layout component:

{% raw %}
```jsx
function Card({ children }) {
  return <div style={{ border: "1px solid #ddd", padding: "1rem" }}>{children}</div>;
}

// Usage:
<Card>
  <h2>Inside Card</h2>
  <p>Any JSX works here!</p>
</Card>
```
{% endraw %}

---

## 2. Rendering Lists with `.map()` and `key`

```jsx
const tasks = [
  { id: 1, title: "Setup Vite", done: true },
  { id: 2, title: "Build components", done: false },
  { id: 3, title: "Connect FastAPI", done: false },
];

export default function App() {
  return (
    <ul>
      {tasks.map((task) => (
        <li key={task.id}>
          {task.title} — {task.done ? "Done" : "Todo"}
        </li>
      ))}
    </ul>
  );
}
```

Warning
{: .label .label-red }
Every item returned from `.map()` needs a **unique, stable `key`** (use database IDs like `task.id`). Avoid using the array `index` as `key` when items can be added, deleted, or reordered — it causes subtle UI bugs!

## Run & Test

```bash
npm run dev
```

Open **http://localhost:5173** and check the DevTools Console (`F12`) to confirm there are no missing-`key` warnings.
