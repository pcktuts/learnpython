---
layout: page
title: Events & Conditional UI
permalink: /react/events-and-conditional-ui/
nav_order: 5
---

# Handling Events & Conditional Rendering

## 1. Events (`onClick`, `onChange`, `onSubmit`)

Pass a **function reference**, do **NOT** call it immediately!

{% raw %}
```jsx
export default function App() {
  function handleGreet(name) {
    alert(`Hello, ${name}!`);
  }

  return (
    <div style={{ padding: "2rem", display: "flex", gap: "0.75rem" }}>
      {/* Pass function reference */}
      <button onClick={() => handleGreet("Anu")}>Greet Anu</button>
      <button onClick={() => console.log("Clicked!")}>Log Click</button>
    </div>
  );
}
```
{% endraw %}

| Wrong ❌ | Right ✅ |
|:---------|:---------|
| `<button onClick={handleGreet("Anu")}>` *(runs immediately on render!)* | `<button onClick={() => handleGreet("Anu")}>` |

---

## 2. Conditional Rendering Patterns

Use the exact JavaScript operators you learned earlier:

{% raw %}
```jsx
function StatusBanner({ isLoading, error, tasks }) {
  // 1. Early return (cleanest for loading/error states!)
  if (isLoading) return <p>Loading tasks...</p>;
  if (error) return <p style={{ color: "red" }}>Error: {error}</p>;

  return (
    <div>
      {/* 2. Ternary (? :) for either/or UI */}
      {tasks.length === 0 ? <p>No tasks yet.</p> : <p>{tasks.length} tasks found.</p>}

      {/* 3. Short-circuit (&&) for optional UI */}
      {tasks.length > 0 && <button>Clear Completed</button>}
    </div>
  );
}
```
{% endraw %}

Tip
{: .label .label-green }
Write `tasks.length > 0 && ...` instead of `tasks.length && ...` — otherwise React literally prints `0` on the screen when the list is empty!

## Run & Test

```bash
npm run dev
```

Open **http://localhost:5173**, click **Greet Anu**, and check the DevTools Console.
