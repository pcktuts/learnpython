---
layout: page
title: Setup with Vite
permalink: /react/setup-with-vite/
nav_order: 2
---

# Setting Up React with Vite

**Vite** is the fast, modern standard for creating React apps (replacing the older, deprecated Create React App).

## 1. Verify Node.js & npm

```bash
node -v
npm -v
```

*(Install Node.js LTS from [nodejs.org](https://nodejs.org/) if missing.)*

## 2. Create Your React Project

```bash
npm create vite@latest tasks-ui -- --template react
cd tasks-ui
npm install
npm run dev
```

Open **http://localhost:5173** — saving any file updates the browser instantly without losing page state!

## 3. Project Folder Tour

```text
tasks-ui/
├── index.html          # Single HTML page with <div id="root"></div>
├── package.json        # Dependencies & scripts ("dev", "build")
├── node_modules/       # Installed packages (git-ignored!)
└── src/
    ├── main.jsx        # Mounts <App /> inside #root
    ├── App.jsx         # Your root React component
    └── index.css       # Global styles
```

## 4. Clean `src/App.jsx`

Replace `src/App.jsx` with this minimal starting point:

{% raw %}
```jsx
export default function App() {
  return (
    <main style={{ fontFamily: "system-ui", padding: "2rem" }}>
      <h1>Hello, React!</h1>
      <p>Built with Vite and connected to FastAPI.</p>
    </main>
  );
}
```
{% endraw %}

## Run & Test

```bash
npm run dev
```

Open **http://localhost:5173**. Keep this terminal running while practicing each lesson!
