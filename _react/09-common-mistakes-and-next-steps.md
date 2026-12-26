---
layout: page
title: Common Mistakes & Next Steps
permalink: /react/common-mistakes/
nav_order: 10
---

# Common React Mistakes & Next Steps

## Top 6 Beginner Mistakes

| Mistake ❌ | Why It Breaks | Fix ✅ |
|:-----------|:--------------|:-------|
| `tasks.push(item); setTasks(tasks);` | Same array reference → React skips re-render | `setTasks([...tasks, item]);` |
| `<button onClick={deleteTask(id)}>` | Calls immediately during render! | `<button onClick={() => deleteTask(id)}>` |
| Missing `key` in `.map()` | React warns & mixes up row state | `<li key={task.id}>` |
| `useEffect(() => { fetch... })` with no `[]` | Causes an **infinite request loop**! | Add `[]` or exact dependencies `[page, search]` |
| `{tasks.length && <List />}` | Prints literal `0` when empty | `{tasks.length > 0 && <List />}` |
| Using `class=` or `for=` in JSX | Reserved JavaScript keywords | Use `className=` and `htmlFor=` |

## How to Build for Production

```bash
npm run build
```

Vite generates optimized static files inside `dist/`, ready to deploy on **Vercel**, **Netlify**, or **Cloudflare Pages** (with your FastAPI + PostgreSQL backend hosted separately on Render, Railway, Fly.io, or a VPS).

## What to Learn Next
1. **Tailwind CSS** — pairs wonderfully with React components.
2. **TypeScript** — adds type safety to props and API responses (just like Python type hints + Pydantic!).
3. **TanStack Query (React Query)** — replaces manual `useEffect` + `loading` + `error` boilerplate with caching and retries.
4. **Environment Variables in Vite** — put `VITE_API_URL=http://127.0.0.1:8000` in `.env` and read it with `import.meta.env.VITE_API_URL`.
