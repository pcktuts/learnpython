---
layout: page
title: State (useState)
permalink: /react/use-state/
nav_order: 6
has_children: true
---

# State with `useState`

Regular variables (`let count = 0`) reset on every render and **never tell React to update the screen**. **`useState`** gives a component **memory** that triggers a re-render whenever it changes.

## 1. Basic Counter

{% raw %}
```jsx
import { useState } from "react";

export default function Counter() {
  const [count, setCount] = useState(0);

  return (
    <div style={{ padding: "2rem" }}>
      <h2>Count: {count}</h2>
      <button onClick={() => setCount((prev) => prev + 1)}>+1</button>
      <button onClick={() => setCount(0)}>Reset</button>
    </div>
  );
}
```
{% endraw %}

* **`setCount((prev) => prev + 1)`** (updater function) is safer than `setCount(count + 1)` when multiple updates happen quickly.

---

## 2. Updating Arrays & Objects Immutably

**Always create a new copy** so React detects the change:

{% raw %}
```jsx
import { useState } from "react";

export default function TasksDemo() {
  const [tasks, setTasks] = useState([
    { id: 1, title: "Learn useState", done: false },
  ]);

  function addTask() {
    const newTask = { id: Date.now(), title: "Practice React", done: false };
    setTasks([...tasks, newTask]); // Add immutably
  }

  function toggleTask(id) {
    setTasks(tasks.map((t) => (t.id === id ? { ...t, done: !t.done } : t)));
  }

  function deleteTask(id) {
    setTasks(tasks.filter((t) => t.id !== id));
  }

  return (
    <div style={{ padding: "2rem" }}>
      <button onClick={addTask}>Add Sample Task</button>
      <ul>
        {tasks.map((task) => (
          <li key={task.id}>
            <span
              onClick={() => toggleTask(task.id)}
              style={{
                textDecoration: task.done ? "line-through" : "none",
                cursor: "pointer",
                marginRight: "0.75rem",
              }}
            >
              {task.title}
            </span>
            <button onClick={() => deleteTask(task.id)}>Delete</button>
          </li>
        ))}
      </ul>
    </div>
  );
}
```
{% endraw %}

## 3. Lifting State Up

When two sibling components need the **same state** (for example `TaskForm` adds tasks and `TaskList` displays them), store `tasks` in their **closest common parent** (`App`) and pass the data + updater functions down via **props**.

## Run & Test

```bash
npm run dev
```

Open **http://localhost:5173** and try adding, toggling, and deleting tasks!
