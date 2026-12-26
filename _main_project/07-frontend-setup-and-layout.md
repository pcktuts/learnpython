---
layout: page
title: Frontend Setup & Architecture
permalink: /main-project/frontend-setup/
nav_order: 10
---

# Phase 5.1: Frontend Architecture & Setup (React + Vite + Tailwind)

In professional React repos, you **never** dump everything into `App.jsx` or copy-paste the same `<button className="...">` classes on 6 pages. We organize code by **responsibility**:

```text
frontend/src/
├── main.jsx                   # Entry point (wraps App with AuthProvider)
├── index.css                  # Tailwind v4 import
├── App.jsx                    # Clean route table + layouts + guards
├── constants/
│   └── jobOptions.js          # Shared enums, labels & status maps (no magic strings!)
├── lib/
│   └── api.js                 # Centralized fetch client + ApiError class
├── hooks/
│   └── useDebounce.js         # Prevents API spam on every search keystroke
├── context/
│   └── AuthContext.jsx        # Global JWT auth state & actions
├── components/
│   ├── ui/                    # Pure reusable primitives (Button, Input, Card, Badge...)
│   ├── layout/                # AppLayout (<Outlet />), Navbar, Footer
│   ├── routing/               # ProtectedRoute (auth + role checks)
│   └── jobs/                  # Feature components (JobCard, JobFilters)
└── pages/                     # Route-level screens (Jobs, Detail, Auth, Dashboards)
```

## 1. Scaffold & Install Packages

From the `hiretrack/` root folder:

```bash
npm create vite@latest frontend -- --template react
cd frontend
npm install react-router tailwindcss @tailwindcss/vite
```

Update `vite.config.js`:

```javascript
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";
import tailwindcss from "@tailwindcss/vite";

export default defineConfig({
  plugins: [react(), tailwindcss()],
});
```

Replace `src/index.css` with `@import "tailwindcss";` and create `.env`:

```text
VITE_API_URL=http://127.0.0.1:8000
```

---

## 2. Shared Constants (`src/constants/jobOptions.js`)

Single source of truth matching your FastAPI/PostgreSQL constraints:

```javascript
export const JOB_TYPES = [
  { value: "", label: "All types" },
  { value: "full-time", label: "Full-time" },
  { value: "remote", label: "Remote" },
  { value: "internship", label: "Internship" },
  { value: "part-time", label: "Part-time" },
];

export const SORT_OPTIONS = [
  { value: "created_at", label: "Newest First" },
  { value: "salary_max", label: "Highest Salary" },
  { value: "title", label: "Title (A–Z)" },
];

export const ROLE_OPTIONS = [
  { value: "candidate", label: "Candidate (Looking for jobs)" },
  { value: "recruiter", label: "Recruiter (Hiring)" },
];

export const JOB_TYPE_TONE = {
  remote: "indigo",
  "full-time": "green",
  internship: "amber",
  "part-time": "blue",
};

export const STATUS_TONE = {
  applied: "gray",
  shortlisted: "blue",
  interview: "amber",
  offer: "green",
  rejected: "red",
};

export const ALLOWED_TRANSITIONS = {
  applied: ["shortlisted", "interview", "rejected"],
  shortlisted: ["interview", "rejected"],
  interview: ["offer", "rejected"],
  offer: [],
  rejected: [],
};
```

---

## 3. Centralized API Client (`src/lib/api.js`)

```javascript
const BASE_URL = import.meta.env.VITE_API_URL || "http://127.0.0.1:8000";

export class ApiError extends Error {
  constructor(message, status) {
    super(message);
    this.name = "ApiError";
    this.status = status;
  }
}

export async function apiRequest(
  path,
  { method = "GET", body, token, signal, isForm = false } = {}
) {
  const headers = {};
  if (token) headers.Authorization = `Bearer ${token}`;
  if (body && !isForm) headers["Content-Type"] = "application/json";

  const res = await fetch(`${BASE_URL}${path}`, {
    method,
    headers,
    signal,
    body: body ? (isForm ? body : JSON.stringify(body)) : undefined,
  });

  if (res.status === 204) return null;

  const data = await res.json().catch(() => null);
  if (!res.ok) {
    const message = Array.isArray(data?.detail)
      ? data.detail.map((e) => e.msg).join(", ")
      : data?.detail || `Request failed (${res.status})`;
    throw new ApiError(message, res.status);
  }
  return data;
}
```

## 4. Custom Hook (`src/hooks/useDebounce.js`)

Waits `300ms` after the user stops typing before firing a search request (avoids 6 API calls when typing `"python"`):

```javascript
import { useEffect, useState } from "react";

export function useDebounce(value, delayMs = 300) {
  const [debounced, setDebounced] = useState(value);

  useEffect(() => {
    const timer = setTimeout(() => setDebounced(value), delayMs);
    return () => clearTimeout(timer);
  }, [value, delayMs]);

  return debounced;
}
```

---

## 5. Auth Context (`src/context/AuthContext.jsx`)

{% raw %}
```jsx
import { createContext, useCallback, useContext, useEffect, useState } from "react";
import { apiRequest } from "../lib/api";

const AuthContext = createContext(null);

export function AuthProvider({ children }) {
  const [token, setToken] = useState(() => localStorage.getItem("access_token") || "");
  const [user, setUser] = useState(null);
  const [loading, setLoading] = useState(Boolean(token));

  const logout = useCallback(() => {
    localStorage.removeItem("access_token");
    localStorage.removeItem("refresh_token");
    setToken("");
    setUser(null);
  }, []);

  useEffect(() => {
    if (!token) {
      setUser(null);
      setLoading(false);
      return;
    }

    const controller = new AbortController();
    apiRequest("/auth/me", { token, signal: controller.signal })
      .then(setUser)
      .catch((err) => {
        if (err.name !== "AbortError") logout();
      })
      .finally(() => setLoading(false));

    return () => controller.abort();
  }, [token, logout]);

  async function login(email, password) {
    const form = new URLSearchParams({ username: email, password });
    const data = await apiRequest("/auth/login", { method: "POST", body: form, isForm: true });
    localStorage.setItem("access_token", data.access_token);
    localStorage.setItem("refresh_token", data.refresh_token);
    setToken(data.access_token);
  }

  async function register(payload) {
    return apiRequest("/auth/register", { method: "POST", body: payload });
  }

  return (
    <AuthContext.Provider
      value={{ token, user, loading, isAuthenticated: Boolean(user), login, register, logout }}
    >
      {children}
    </AuthContext.Provider>
  );
}

export function useAuth() {
  const ctx = useContext(AuthContext);
  if (!ctx) throw new Error("useAuth must be used inside <AuthProvider>");
  return ctx;
}
```
{% endraw %}

---

## 6. Layout, Navbar & Route Guard

### `src/components/layout/AppLayout.jsx`

```jsx
import { Outlet } from "react-router";
import Footer from "./Footer";
import Navbar from "./Navbar";

export default function AppLayout() {
  return (
    <div className="flex min-h-screen flex-col bg-gray-50 text-gray-900">
      <Navbar />
      <main className="mx-auto w-full max-w-6xl flex-1 px-4 py-8">
        <Outlet />
      </main>
      <Footer />
    </div>
  );
}
```

### `src/components/layout/Footer.jsx`

```jsx
export default function Footer() {
  return (
    <footer className="border-t border-gray-200 bg-white py-5 text-center text-xs text-gray-500">
      © {new Date().getFullYear()} HireTrack · Built with React, FastAPI &amp; PostgreSQL
    </footer>
  );
}
```

### `src/components/routing/ProtectedRoute.jsx`

```jsx
import { Navigate } from "react-router";
import Spinner from "../ui/Spinner";
import { useAuth } from "../../context/AuthContext";

export default function ProtectedRoute({ allowedRoles, children }) {
  const { user, loading } = useAuth();

  if (loading) return <Spinner label="Checking session..." />;
  if (!user) return <Navigate to="/login" replace />;
  if (allowedRoles && !allowedRoles.includes(user.role)) {
    return <Navigate to="/" replace />;
  }

  return children;
}
```

---

## 7. Clean Route Table (`src/App.jsx`)

```jsx
import { BrowserRouter, Route, Routes } from "react-router";
import AppLayout from "./components/layout/AppLayout";
import ProtectedRoute from "./components/routing/ProtectedRoute";
import CandidateDashboard from "./pages/CandidateDashboard";
import JobDetailPage from "./pages/JobDetailPage";
import JobsPage from "./pages/JobsPage";
import LoginPage from "./pages/LoginPage";
import NotFoundPage from "./pages/NotFoundPage";
import RecruiterDashboard from "./pages/RecruiterDashboard";
import RegisterPage from "./pages/RegisterPage";

export default function App() {
  return (
    <BrowserRouter>
      <Routes>
        <Route element={<AppLayout />}>
          <Route path="/" element={<JobsPage />} />
          <Route path="/jobs/:id" element={<JobDetailPage />} />
          <Route path="/login" element={<LoginPage />} />
          <Route path="/register" element={<RegisterPage />} />

          <Route
            path="/applications"
            element={
              <ProtectedRoute allowedRoles={["candidate"]}>
                <CandidateDashboard />
              </ProtectedRoute>
            }
          />
          <Route
            path="/recruiter"
            element={
              <ProtectedRoute allowedRoles={["recruiter"]}>
                <RecruiterDashboard />
              </ProtectedRoute>
            }
          />

          <Route path="*" element={<NotFoundPage />} />
        </Route>
      </Routes>
    </BrowserRouter>
  );
}
```

Wrap `<App />` with `<AuthProvider>` in `src/main.jsx`.

Next, build your **reusable UI primitive library** (`Button`, `Input`, `Select`, `Badge`, `Card`, `Spinner`, `EmptyState`, `Alert`, `Pagination`) in [Phase 5.2: Reusable UI Components]({{ '/main-project/reusable-ui-components/' | relative_url }})!
