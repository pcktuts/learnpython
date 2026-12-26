---
layout: page
title: Auth & Context API
permalink: /react/context-auth/
nav_order: 8
---

# Context API & JWT Auth with FastAPI

When many components need the **same global data** (like the logged-in user and JWT token), passing props through 5 levels gets messy ("prop drilling"). **Context API** shares that state cleanly across the entire app.

## 1. Create `src/AuthContext.jsx`

{% raw %}
```jsx
import { createContext, useContext, useState } from "react";

const AuthContext = createContext(null);

export function AuthProvider({ children }) {
  const [token, setToken] = useState(() => localStorage.getItem("token") || "");

  function login(newToken) {
    localStorage.setItem("token", newToken);
    setToken(newToken);
  }

  function logout() {
    localStorage.removeItem("token");
    setToken("");
  }

  return (
    <AuthContext.Provider value={{ token, isAuthenticated: Boolean(token), login, logout }}>
      {children}
    </AuthContext.Provider>
  );
}

export function useAuth() {
  return useContext(AuthContext);
}
```
{% endraw %}

## 2. Wrap `<App />` in `src/main.jsx`

```jsx
import { StrictMode } from "react";
import { createRoot } from "react-dom/client";
import { AuthProvider } from "./AuthContext";
import App from "./App.jsx";

createRoot(document.getElementById("root")).render(
  <StrictMode>
    <AuthProvider>
      <App />
    </AuthProvider>
  </StrictMode>
);
```

## 3. Login Page Posting to FastAPI `/auth/login`

Remember FastAPI's `OAuth2PasswordRequestForm` expects **`application/x-www-form-urlencoded`** (`URLSearchParams`), not JSON:

{% raw %}
```jsx
import { useState } from "react";
import { useNavigate } from "react-router";
import { useAuth } from "./AuthContext";

const API_URL = "http://127.0.0.1:8000";

export default function LoginPage() {
  const { login } = useAuth();
  const navigate = useNavigate();
  const [email, setEmail] = useState("");
  const [password, setPassword] = useState("");
  const [error, setError] = useState("");

  async function handleSubmit(e) {
    e.preventDefault();
    setError("");

    const body = new URLSearchParams({ username: email, password });
    const res = await fetch(`${API_URL}/auth/login`, {
      method: "POST",
      headers: { "Content-Type": "application/x-www-form-urlencoded" },
      body,
    });

    if (!res.ok) {
      setError("Invalid email or password");
      return;
    }

    const data = await res.json();
    login(data.access_token);
    navigate("/");
  }

  return (
    <form onSubmit={handleSubmit} style={{ display: "grid", gap: "0.75rem", maxWidth: "320px" }}>
      <h2>Login</h2>
      <input type="email" placeholder="Email" value={email} onChange={(e) => setEmail(e.target.value)} required />
      <input type="password" placeholder="Password" value={password} onChange={(e) => setPassword(e.target.value)} required />
      {error && <p style={{ color: "#dc2626" }}>{error}</p>}
      <button type="submit">Sign In</button>
    </form>
  );
}
```
{% endraw %}

## 4. Protected Route Wrapper

```jsx
import { Navigate } from "react-router";
import { useAuth } from "./AuthContext";

export function ProtectedRoute({ children }) {
  const { isAuthenticated } = useAuth();
  return isAuthenticated ? children : <Navigate to="/login" replace />;
}
```

When calling protected FastAPI routes, attach the Bearer token:

```javascript
fetch(`${API_URL}/tasks`, {
  headers: { Authorization: `Bearer ${token}` },
});
```

## Run & Test
1. Start FastAPI (`fastapi dev app/main.py`) with CORS enabled for `http://localhost:5173`.
2. Start React (`npm run dev`).
3. Visit `/login`, sign in with a registered user, and confirm protected routes load with your JWT token!
