---
layout: page
title: The Box Model
permalink: /html-css/box-model/
nav_order: 7
---

# The CSS Box Model

Every HTML element is treated as a rectangular **box** made of 4 layers (inside to outside):

```text
┌─────────────────── Margin (space outside) ───────────────────┐
│  ┌──────────────── Border (visible outline) ──────────────┐  │
│  │  ┌───────────── Padding (space inside) ─────────────┐  │  │
│  │  │             Content (text / image)               │  │  │
│  │  └──────────────────────────────────────────────────┘  │  │
│  └────────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────────┘
```

| Layer | Purpose | Example |
|:------|:--------|:--------|
| **Content** | Text, image, or nested elements | `width: 300px;` |
| **Padding** | Breathing room *inside* the border | `padding: 1.5rem;` |
| **Border** | Line around the padding | `border: 1px solid #d1d5db;` |
| **Margin** | Empty space *outside* the border | `margin: 1rem auto;` |

---

## Always Start with `box-sizing: border-box`

By default, CSS *adds* `padding` and `border` on top of `width` (so a `300px` box with `20px` padding becomes `340px` wide!). Adding this reset at the top of every stylesheet fixes that forever:

```css
*,
*::before,
*::after {
  box-sizing: border-box;
}

body {
  margin: 0;
}
```

Now `width: 300px` means the **total** box width stays `300px`.

---

## Shorthand for `padding` and `margin`

```css
.box {
  padding: 1rem;                  /* All 4 sides */
  padding: 1rem 2rem;             /* Top/Bottom  | Left/Right */
  padding: 1rem 2rem 1.5rem;      /* Top | Left/Right | Bottom */
  padding: 1rem 2rem 1.5rem 0.5rem; /* Top | Right | Bottom | Left (clockwise) */
}
```

## Centering a Container & Building a Card

```css
.container {
  width: 90%;
  max-width: 1000px;
  margin: 0 auto; /* Centers horizontally when width/max-width is set */
}

.card {
  background-color: #ffffff;
  border: 1px solid #e5e7eb;
  border-radius: 12px;
  padding: 1.5rem;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.06);
}
```

---

## The `display` Property

| Value | Behavior | Examples |
|:------|:---------|:---------|
| `block` | Starts on a new line, takes full width available | `<div>`, `<p>`, `<h1>`, `<section>` |
| `inline` | Flows inside text, ignores `width`/`height` and top/bottom `margin` | `<span>`, `<a>`, `<strong>` |
| `inline-block` | Flows inline, **respects** `width`, `height`, `padding`, `margin` | Badges, inline buttons |
| `none` | Completely hides the element (takes no space) | Toggled menus/modals |
| `flex` / `grid` | Turns element into a modern layout container | Navbars, card grids |
