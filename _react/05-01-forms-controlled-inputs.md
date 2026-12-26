---
layout: page
title: Forms & Controlled Inputs
permalink: /react/forms-and-controlled-inputs/
nav_order: 1
parent: State (useState)
---

# Forms & Controlled Inputs

In React, a **controlled input** stores its value in `useState` so React is always the **single source of truth**.

{% raw %}
```jsx
import { useState } from "react";

export default function RegisterForm() {
  const [form, setForm] = useState({ email: "", password: "" });
  const [error, setError] = useState("");
  const [submitted, setSubmitted] = useState(false);

  function handleChange(e) {
    const { name, value } = e.target;
    setForm({ ...form, [name]: value }); // Dynamic key update!
  }

  function handleSubmit(e) {
    e.preventDefault(); // Prevent full page reload!

    if (form.password.length < 8) {
      setError("Password must be at least 8 characters.");
      return;
    }

    setError("");
    setSubmitted(true);
    console.log("Ready to POST to FastAPI:", form);
  }

  return (
    <form onSubmit={handleSubmit} style={{ display: "grid", gap: "0.75rem", maxWidth: "320px", padding: "2rem" }}>
      <label htmlFor="email">Email</label>
      <input
        id="email"
        name="email"
        type="email"
        value={form.email}
        onChange={handleChange}
        required
      />

      <label htmlFor="password">Password</label>
      <input
        id="password"
        name="password"
        type="password"
        value={form.password}
        onChange={handleChange}
        required
      />

      {error && <p style={{ color: "#dc2626" }}>{error}</p>}
      {submitted && <p style={{ color: "#16a34a" }}>Submitted!</p>}

      <button type="submit">Register</button>
    </form>
  );
}
```
{% endraw %}

### Key Pattern: `[name]: value`
Using computed property names (`{ ...form, [name]: value }`) lets **one** `handleChange` function handle 2 or 20 inputs cleanly!

## Run & Test

```bash
npm run dev
```

Open **http://localhost:5173**, test submitting a short password (shows error), then an 8+ character password (shows `Submitted!` and logs in Console).
