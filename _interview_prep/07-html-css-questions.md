---
layout: page
title: HTML & CSS Questions
permalink: /interview-prep/html-css/
nav_order: 8
---

# HTML & CSS Interview Questions

---

### 1. What is Semantic HTML and why does it matter?
<details markdown="1">
<summary>Show Answer</summary>

Using meaningful tags (`<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<footer>`) instead of generic `<div>`s. Improves **accessibility** (screen readers), **SEO**, and **code readability**.

</details>

### 2. Why is `<label for="...">` paired with `<input id="...">` important?
<details markdown="1">
<summary>Show Answer</summary>

Clicking the label focuses/toggles the input (bigger touch target on mobile!), and screen readers announce the field's purpose properly. (`htmlFor` in React JSX.)

</details>

### 3. Explain the CSS Box Model and `box-sizing: border-box`.
<details markdown="1">
<summary>Show Answer</summary>

Every element has 4 layers: **content → padding → border → margin**.
* Default `content-box`: `padding` and `border` are **added on top of** `width`.
* **`border-box`**: `padding` and `border` fit **inside** `width` — predictable responsive layouts!

</details>

### 4. `display: none` vs `visibility: hidden` vs `opacity: 0`?
<details markdown="1">
<summary>Show Answer</summary>

* **`display: none`**: removes element from layout (takes **no space**, not clickable).
* **`visibility: hidden`**: invisible, **keeps its space**, not clickable.
* **`opacity: 0`**: transparent, **keeps its space**, **still clickable** unless `pointer-events: none`.

</details>

### 5. Flexbox vs CSS Grid — when to use each?
<details markdown="1">
<summary>Show Answer</summary>

* **Flexbox**: **1D** (either row **or** column) — navbars, button groups, centering.
* **CSS Grid**: **2D** (rows **and** columns together) — card galleries, dashboards, page layouts. Real apps combine both!

</details>

### 6. Explain CSS Specificity order.
<details markdown="1">
<summary>Show Answer</summary>

Highest to lowest: **Inline `style`** → **ID (`#id`)** → **Class / pseudo-class / attribute (`.card`, `:hover`)** → **Element (`p`, `div`)**. Ties are broken by **source order** (later rule wins). Avoid `!important`.

</details>

### 7. `px` vs `%` vs `em` vs `rem` vs `vw`/`vh`?
<details markdown="1">
<summary>Show Answer</summary>

* **`px`**: fixed pixels (borders, tiny shadows).
* **`%`**: relative to parent container.
* **`em`**: relative to **current element's** font size.
* **`rem`**: relative to **root `<html>`** font size (best for fonts & spacing — respects user zoom!).
* **`vw` / `vh`**: 1% of viewport width / height.

</details>

### 8. Compare `position: static`, `relative`, `absolute`, `fixed`, `sticky`.
<details markdown="1">
<summary>Show Answer</summary>

* **`static`**: default normal flow.
* **`relative`**: stays in flow; anchor for `absolute` children.
* **`absolute`**: removed from flow; positioned relative to nearest positioned ancestor.
* **`fixed`**: pinned to the viewport (modals, floating buttons).
* **`sticky`**: behaves normally until scrolled to `top`/`bottom`, then sticks inside its parent.

</details>

### 9. What is "mobile-first" responsive design?
<details markdown="1">
<summary>Show Answer</summary>

Writing base CSS for **small mobile screens** first (single column, minimal overrides), then enhancing upward using `@media (min-width: 768px)` and `1024px`. Cleaner, leaner CSS that matches Tailwind's `sm:`, `md:`, `lg:` breakpoints.

</details>

### 10. Why do we need `<meta name="viewport" content="width=device-width, initial-scale=1.0">`?
<details markdown="1">
<summary>Show Answer</summary>

Without it, mobile browsers zoom out pretending the screen is ~980px wide, making text tiny and preventing mobile media queries from matching properly.

</details>

### 11. How do you make a wide HTML table responsive on mobile?
<details markdown="1">
<summary>Show Answer</summary>

Wrap the `<table>` inside a container with `overflow-x: auto;` so only the table scrolls horizontally instead of breaking the whole page layout.

</details>

### 12. How do you center a div horizontally and vertically?
<details markdown="1">
<summary>Show Answer</summary>

With Flexbox: `display: flex; justify-content: center; align-items: center;` — or Grid: `display: grid; place-items: center;`.

</details>
