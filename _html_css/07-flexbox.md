---
layout: page
title: Flexbox
permalink: /html-css/flexbox/
nav_order: 9
---

# Flexbox (1D Layouts)

**Flexbox** arranges items along **one direction** at a time — either a **row** or a **column**. It is ideal for navigation bars, button groups, centering content, and flexible card rows.

## Container vs Items

Apply `display: flex;` to the **parent** (flex container). Its direct children become **flex items**.

```text
Main axis (horizontal when flex-direction: row)
──────────────────────────────────────────────►
  [ Item 1 ]   [ Item 2 ]   [ Item 3 ]
```

## Most-Used Flexbox Properties

### On the Container (Parent)

| Property | Common Values | What It Does |
|:---------|:--------------|:-------------|
| `display` | `flex` | Turns on Flexbox |
| `flex-direction` | `row` (default), `column` | Sets main axis direction |
| `justify-content` | `flex-start`, `center`, `space-between`, `space-around`, `flex-end` | Aligns items along the **main axis** |
| `align-items` | `stretch` (default), `center`, `flex-start`, `flex-end` | Aligns items along the **cross axis** |
| `flex-wrap` | `nowrap` (default), `wrap` | Allows items to wrap onto the next line on small screens |
| `gap` | `1rem`, `16px 24px` | Clean spacing between items |

### On the Items (Children)

| Property | Example | What It Does |
|:---------|:--------|:-------------|
| `flex` | `flex: 1;` | Item grows to share remaining space equally |
| `flex-basis` | `flex: 1 1 250px;` | Ideal starting size before growing/shrinking |
| `align-self` | `align-self: flex-end;` | Overrides `align-items` for one item |

---

## Example 1: Responsive Navigation Bar

```html
<header class="navbar">
  <a class="logo" href="#">LPM</a>
  <nav class="nav-links">
    <a href="#about">About</a>
    <a href="#courses">Courses</a>
    <a href="#contact">Contact</a>
  </nav>
</header>
```

```css
.navbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 1rem;
  padding: 1rem 1.5rem;
  background-color: #111827;
}

.navbar a {
  color: #ffffff;
  text-decoration: none;
}

.logo {
  font-size: 1.25rem;
  font-weight: 700;
}

.nav-links {
  display: flex;
  gap: 1.25rem;
}
```

## Example 2: Center Anything Perfectly

```css
.center-box {
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 200px;
}
```

## Example 3: Equal-Width Wrapping Cards

```css
.card-row {
  display: flex;
  flex-wrap: wrap;
  gap: 1rem;
}

.card {
  flex: 1 1 240px; /* Grow, shrink, minimum ideal width 240px */
  padding: 1.25rem;
  border: 1px solid #e5e7eb;
  border-radius: 10px;
}
```

Tip
{: .label .label-green }
`gap` is cleaner than adding margins to children because it adds space **only between** items — never extra space on the outer edges.
