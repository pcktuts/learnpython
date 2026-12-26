---
layout: page
title: CSS Basics
permalink: /html-css/css-basics/
nav_order: 6
has_children: true
---

# CSS Basics

**CSS** (Cascading Style Sheets) controls how your HTML looks — colors, fonts, spacing, borders, and responsive layouts.

## 3 Ways to Add CSS

1. **Inline CSS** (directly on an element — avoid for real projects):
   ```html
   <p style="color: blue;">Hello</p>
   ```
2. **Internal CSS** (inside `<style>` in `<head>` — fine for quick single-page demos):
   ```html
   <style>
     p { color: blue; }
   </style>
   ```
3. **External CSS** (separate `.css` file — **best practice!**):
   ```html
   <head>
     <meta charset="UTF-8">
     <meta name="viewport" content="width=device-width, initial-scale=1.0">
     <title>My Site</title>
     <link rel="stylesheet" href="style.css">
   </head>
   ```

Best practice
{: .label .label-green }
Always use an external `style.css` file so you can reuse the same styles across multiple pages and keep structure separate from design.

---

## Anatomy of a CSS Rule

```css
/* Selector { property: value; } */
p {
  color: #1f2937;
  font-size: 1rem;
}
```

* **Selector (`p`):** Which HTML element(s) to style.
* **Property (`color`):** What visual feature to change.
* **Value (`#1f2937`):** The setting for that property.
* Every declaration ends with a **semicolon (`;`)**.

---

## Essential CSS Selectors

| Selector | Example | Matches |
|:---------|:--------|:--------|
| **Element** | `h1 { ... }` | All `<h1>` tags |
| **Class** | `.card { ... }` | All elements with `class="card"` (reusable!) |
| **ID** | `#hero { ... }` | The one element with `id="hero"` |
| **Group** | `h1, h2 { ... }` | Both `<h1>` and `<h2>` |
| **Descendant** | `nav a { ... }` | All `<a>` links inside `<nav>` |
| **Pseudo-class** | `a:hover { ... }` | Links when hovered by mouse |
| **Universal** | `* { ... }` | Every element on the page |

```css
/* Common class + hover example */
.btn {
  background-color: #2563eb;
  color: white;
  padding: 0.6rem 1.2rem;
  border: none;
  border-radius: 6px;
  cursor: pointer;
}

.btn:hover {
  background-color: #1d4ed8;
}

/* Keyboard focus styling (good for accessibility) */
.btn:focus-visible {
  outline: 3px solid #93c5fd;
  outline-offset: 2px;
}
```

Tip
{: .label .label-green }
Prefer **classes** (`.btn`, `.card`) for styling and save **IDs** for unique landmarks, form `for`/`id` pairs, and anchor jumps (`#contact`).
