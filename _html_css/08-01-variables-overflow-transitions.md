---
layout: page
title: Variables, Overflow & Transitions
permalink: /html-css/variables-overflow-transitions/
nav_order: 11
---

# CSS Variables, Overflow & Transitions

These three practical features make full-stack apps much easier to **theme**, **keep responsive on mobile**, and **feel polished**.

---

## 1. CSS Variables (Custom Properties)

Define reusable colors, spacing, or radii once inside `:root` and reuse them anywhere with `var(...)`:

```css
:root {
  --primary: #2563eb;
  --primary-hover: #1d4ed8;
  --bg: #ffffff;
  --text: #1f2937;
  --radius: 8px;
}

body {
  background-color: var(--bg);
  color: var(--text);
}

.btn {
  background-color: var(--primary);
  border-radius: var(--radius);
}

.btn:hover {
  background-color: var(--primary-hover);
}
```

### Bonus: Easy Dark Mode Toggle

Change only the variables on a class or attribute — the whole site updates automatically:

```css
[data-theme="dark"] {
  --bg: #0f172a;
  --text: #f1f5f9;
}
```

---

## 2. Overflow & Responsive Tables

`overflow` controls what happens when content is **bigger than its box**:

| Value | Behavior |
|:------|:---------|
| `visible` | Default; content spills outside the box |
| `hidden` | Clips overflowing content (great for rounded image cards) |
| `auto` | Adds scrollbars **only when needed** |
| `scroll` | Always shows scrollbars |

### Responsive Data Tables (Essential for Full-Stack Dashboards)

Wide tables break mobile layouts. Wrap every `<table>` in a container with `overflow-x: auto`:

```html
<div class="table-wrap">
  <table>
    <thead>
      <tr>
        <th>ID</th>
        <th>Student</th>
        <th>Email</th>
        <th>Course</th>
        <th>Status</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>1</td>
        <td>Anu Menon</td>
        <td>anu@example.com</td>
        <td>Full-Stack Python</td>
        <td>Active</td>
      </tr>
    </tbody>
  </table>
</div>
```

```css
.table-wrap {
  width: 100%;
  overflow-x: auto; /* Scrolls table horizontally instead of breaking the page */
}

table {
  width: 100%;
  border-collapse: collapse;
  min-width: 560px;
}

th,
td {
  padding: 0.75rem 1rem;
  border-bottom: 1px solid #e5e7eb;
  text-align: left;
}
```

---

## 3. Simple Transitions & Subtle Transforms

Instead of colors or cards snapping instantly on hover, animate them smoothly in 2 lines:

```css
.btn {
  background-color: var(--primary);
  transition: background-color 0.2s ease, transform 0.2s ease;
}

.btn:hover {
  background-color: var(--primary-hover);
  transform: translateY(-2px); /* Slight lift */
}

.card {
  transition: box-shadow 0.2s ease, transform 0.2s ease;
}

.card:hover {
  transform: translateY(-4px);
  box-shadow: 0 10px 24px rgba(0, 0, 0, 0.08);
}
```

### Accessibility Respect

Users sensitive to motion can disable animations in their OS settings. Respect it with:

```css
@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    transition: none !important;
    animation: none !important;
  }
}
```

Tip
{: .label .label-green }
Stick to animating `color`, `background-color`, `opacity`, `box-shadow`, and `transform` — they stay silky smooth on both laptops and phones.
