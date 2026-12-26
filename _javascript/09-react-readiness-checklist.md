---
layout: page
title: Ready for React?
permalink: /javascript/react-readiness-checklist/
nav_order: 10
---

# JavaScript → React Bridge Guide

Every React pattern is just a JavaScript feature you already learned. Use this cheat sheet when you start React!

| JavaScript Feature | How It Looks in React |
|:-------------------|:----------------------|
| **Arrow functions** | `const Button = () => <button>Click</button>;` |
| **Object destructuring** | `function TaskCard({ title, done }) { ... }` *(props!)* |
| **Array destructuring** | `const [tasks, setTasks] = useState([]);` |
| **Ternary operator (`? :`)** | `{isLoading ? <Spinner /> : <TaskList />}` |
| **Short-circuit (`&&`)** | `{error && <p className="error">{error}</p>}` |
| **`.map()`** | `{tasks.map((t) => <li key={t.id}>{t.title}</li>)}` |
| **Spread (`...`) add item** | `setTasks([...tasks, newTask]);` |
| **`.map()` + `...` update item** | `setTasks(tasks.map((t) => t.id === id ? { ...t, done: !t.done } : t));` |
| **`.filter()` delete item** | `setTasks(tasks.filter((t) => t.id !== id));` |
| **`async` / `await` + `fetch`** | Inside `useEffect(...)` or event handlers |
| **ES Modules (`import`/`export`)** | `import TaskCard from "./TaskCard";` |
| **Optional chaining (`?.`) & `??`** | `{user?.name ?? "Guest"}` |

## Self-Check Before Starting React
Can you do all 5 of these **without looking**?
- [ ] Write an arrow function that returns a new object using implicit return `({ ... })`.
- [ ] Destructure `{ name, email = "N/A" }` directly in a function's parameters.
- [ ] Add, update, and remove an item from an array of objects **without** mutating the original array.
- [ ] Fetch JSON from a FastAPI endpoint using `async`/`await`, `res.ok`, and `try`/`catch`.
- [ ] Export a helper from one file and import it into another using ES modules.

If yes — **you are 100% ready for React!**
