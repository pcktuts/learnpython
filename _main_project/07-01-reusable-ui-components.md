---
layout: page
title: Reusable UI Components
permalink: /main-project/reusable-ui-components/
nav_order: 11
---

# Phase 5.2: Reusable UI Components (`src/components/ui/`)

Instead of copy-pasting raw Tailwind strings into every page, create a tiny, **zero-logic UI library** once and reuse it everywhere. This is the exact pattern used in real React teams (and the foundation of libraries like shadcn/ui!).

---

## 1. `Button.jsx` (Variants + Sizes + Loading)

```jsx
const VARIANTS = {
  primary: "bg-indigo-600 text-white hover:bg-indigo-700 disabled:bg-indigo-300",
  secondary: "border border-gray-300 bg-white text-gray-800 hover:bg-gray-50 disabled:opacity-40",
  danger: "bg-red-600 text-white hover:bg-red-700 disabled:bg-red-300",
  ghost: "text-indigo-600 hover:bg-indigo-50",
};

const SIZES = {
  sm: "px-3 py-1.5 text-xs",
  md: "px-4 py-2 text-sm",
  lg: "px-5 py-2.5 text-sm",
};

export default function Button({
  variant = "primary",
  size = "md",
  loading = false,
  disabled = false,
  className = "",
  type = "button",
  children,
  ...props
}) {
  return (
    <button
      type={type}
      disabled={disabled || loading}
      className={`inline-flex items-center justify-center rounded-lg font-semibold transition focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-indigo-600 disabled:cursor-not-allowed ${VARIANTS[variant]} ${SIZES[size]} ${className}`}
      {...props}
    >
      {loading ? "Please wait..." : children}
    </button>
  );
}
```

---

## 2. `Input.jsx` & `Select.jsx` (Accessible Labels Built In)

`src/components/ui/Input.jsx`:

```jsx
import { useId } from "react";

export default function Input({ label, error, className = "", ...props }) {
  const autoId = useId();
  const inputId = props.id || autoId;

  return (
    <div className="space-y-1">
      {label && (
        <label htmlFor={inputId} className="block text-sm font-medium text-gray-700">
          {label}
        </label>
      )}
      <input
        id={inputId}
        className={`w-full rounded-lg border bg-white px-3 py-2 text-sm text-gray-900 placeholder:text-gray-400 focus:border-indigo-500 focus:outline-none focus:ring-2 focus:ring-indigo-100 ${
          error ? "border-red-400" : "border-gray-300"
        } ${className}`}
        {...props}
      />
      {error && <p className="text-xs text-red-600">{error}</p>}
    </div>
  );
}
```

`src/components/ui/Select.jsx`:

```jsx
import { useId } from "react";

export default function Select({ label, options = [], className = "", ...props }) {
  const autoId = useId();
  const selectId = props.id || autoId;

  return (
    <div className="space-y-1">
      {label && (
        <label htmlFor={selectId} className="block text-sm font-medium text-gray-700">
          {label}
        </label>
      )}
      <select
        id={selectId}
        className={`w-full rounded-lg border border-gray-300 bg-white px-3 py-2 text-sm text-gray-900 focus:border-indigo-500 focus:outline-none focus:ring-2 focus:ring-indigo-100 ${className}`}
        {...props}
      >
        {options.map((opt) => (
          <option key={opt.value} value={opt.value}>
            {opt.label}
          </option>
        ))}
      </select>
    </div>
  );
}
```

---

## 3. `Card.jsx` & `Badge.jsx`

`src/components/ui/Card.jsx`:

```jsx
export default function Card({ className = "", children }) {
  return (
    <div className={`rounded-xl border border-gray-200 bg-white p-5 shadow-sm ${className}`}>
      {children}
    </div>
  );
}
```

`src/components/ui/Badge.jsx`:

```jsx
const TONES = {
  gray: "bg-gray-100 text-gray-700",
  blue: "bg-blue-100 text-blue-700",
  indigo: "bg-indigo-50 text-indigo-700",
  amber: "bg-amber-100 text-amber-800",
  green: "bg-green-100 text-green-700",
  red: "bg-red-100 text-red-700",
};

export default function Badge({ tone = "gray", className = "", children }) {
  return (
    <span
      className={`inline-block rounded-full px-2.5 py-0.5 text-xs font-semibold capitalize ${TONES[tone] || TONES.gray} ${className}`}
    >
      {children}
    </span>
  );
}
```

---

## 4. Feedback States (`Alert`, `Spinner`, `EmptyState`)

`src/components/ui/Alert.jsx`:

```jsx
const STYLES = {
  error: "border-red-200 bg-red-50 text-red-700",
  success: "border-green-200 bg-green-50 text-green-700",
  info: "border-blue-200 bg-blue-50 text-blue-700",
};

export default function Alert({ type = "info", children }) {
  if (!children) return null;
  return (
    <div role="alert" className={`rounded-lg border px-4 py-2.5 text-sm font-medium ${STYLES[type]}`}>
      {children}
    </div>
  );
}
```

`src/components/ui/Spinner.jsx`:

```jsx
export default function Spinner({ label = "Loading..." }) {
  return (
    <div className="flex items-center justify-center gap-2 py-12 text-sm text-gray-500">
      <span className="h-5 w-5 animate-spin rounded-full border-2 border-indigo-200 border-t-indigo-600" />
      <span>{label}</span>
    </div>
  );
}
```

`src/components/ui/EmptyState.jsx`:

```jsx
export default function EmptyState({ title, description, action }) {
  return (
    <div className="rounded-xl border border-dashed border-gray-300 bg-white px-6 py-10 text-center">
      <h3 className="text-base font-semibold text-gray-900">{title}</h3>
      {description && <p className="mt-1 text-sm text-gray-500">{description}</p>}
      {action && <div className="mt-4">{action}</div>}
    </div>
  );
}
```

---

## 5. `Pagination.jsx`

```jsx
import Button from "./Button";

export default function Pagination({ page, totalPages, hasPrev, hasNext, onPageChange }) {
  if (totalPages <= 1) return null;

  return (
    <div className="mt-6 flex items-center justify-between">
      <Button variant="secondary" disabled={!hasPrev} onClick={() => onPageChange(page - 1)}>
        Prev
      </Button>
      <span className="text-sm font-medium text-gray-600">
        Page {page} of {totalPages}
      </span>
      <Button variant="secondary" disabled={!hasNext} onClick={() => onPageChange(page + 1)}>
        Next
      </Button>
    </div>
  );
}
```

---

## 6. `Navbar.jsx` (Using Reusable `Button`)

`src/components/layout/Navbar.jsx`:

```jsx
import { useState } from "react";
import { Link } from "react-router";
import Button from "../ui/Button";
import { useAuth } from "../../context/AuthContext";

export default function Navbar() {
  const { user, logout } = useAuth();
  const [open, setOpen] = useState(false);

  const dashPath = user?.role === "recruiter" ? "/recruiter" : "/applications";

  return (
    <header className="sticky top-0 z-50 border-b border-gray-200 bg-white">
      <div className="mx-auto flex max-w-6xl items-center justify-between px-4 py-3">
        <Link to="/" className="text-lg font-extrabold tracking-tight text-indigo-600">
          HireTrack
        </Link>

        <Button
          variant="secondary"
          size="sm"
          className="md:hidden"
          onClick={() => setOpen((o) => !o)}
          aria-expanded={open}
        >
          Menu
        </Button>

        <nav className="hidden items-center gap-5 text-sm font-medium md:flex">
          <Link to="/" className="text-gray-700 hover:text-indigo-600">Jobs</Link>
          {user ? (
            <>
              <Link to={dashPath} className="text-gray-700 hover:text-indigo-600">Dashboard</Link>
              <Button variant="secondary" size="sm" onClick={logout}>Logout</Button>
            </>
          ) : (
            <>
              <Link to="/login" className="text-gray-700 hover:text-indigo-600">Login</Link>
              <Link to="/register">
                <Button size="sm">Sign Up</Button>
              </Link>
            </>
          )}
        </nav>
      </div>

      {open && (
        <nav className="flex flex-col gap-3 border-t border-gray-100 bg-white px-4 py-3 text-sm md:hidden">
          <Link to="/" onClick={() => setOpen(false)}>Jobs</Link>
          {user ? (
            <>
              <Link to={dashPath} onClick={() => setOpen(false)}>Dashboard</Link>
              <button onClick={() => { logout(); setOpen(false); }} className="text-left font-medium text-red-600">
                Logout
              </button>
            </>
          ) : (
            <>
              <Link to="/login" onClick={() => setOpen(false)}>Login</Link>
              <Link to="/register" onClick={() => setOpen(false)}>Sign Up</Link>
            </>
          )}
        </nav>
      )}
    </header>
  );
}
```

### What Students Just Learned
* **Composition over copy-paste:** One fix in `Button.jsx` updates every button in the app.
* **Accessibility built into primitives:** `useId()` automatically links every `<label>` to its `<input>`, and `Alert` uses `role="alert"`.
* **Variant maps + rest props (`...props`):** Industry-standard React component API design.
