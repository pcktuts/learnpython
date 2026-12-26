---
layout: page
title: CSS Grid
permalink: /html-css/css-grid/
nav_order: 10
---

# CSS Grid (2D Layouts)

**CSS Grid** arranges items in **rows AND columns** at the same time. It shines for card galleries, dashboards, and full page skeletons.

## Basic 3-Column Grid

```html
<div class="grid">
  <div class="box">1</div>
  <div class="box">2</div>
  <div class="box">3</div>
  <div class="box">4</div>
  <div class="box">5</div>
  <div class="box">6</div>
</div>
```

```css
.grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 1rem;
}

.box {
  background-color: #eef2ff;
  padding: 2rem;
  text-align: center;
  border-radius: 8px;
}
```

* **`1fr`** = 1 fraction of the remaining free space.
* **`repeat(3, 1fr)`** is shorthand for `1fr 1fr 1fr` (3 equal columns).
* **`gap: 1rem`** adds spacing between both rows and columns.

---

## Magic Responsive Grid (No Media Query Needed!)

This one-liner automatically changes the number of columns to fit the screen width:

```css
.card-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
  gap: 1.25rem;
}
```

How it works:
* Each card is at least **`240px`** wide and expands evenly (`1fr`) to fill the row.
* **`auto-fit`** automatically places as many columns as fit on desktop, tablet, or mobile (down to 1 column on narrow phones!).

## Spanning Columns (Sidebar + Content)

```css
.page-layout {
  display: grid;
  grid-template-columns: 1fr; /* Mobile: stacked */
  gap: 1.5rem;
}

@media (min-width: 768px) {
  .page-layout {
    grid-template-columns: 250px 1fr; /* Desktop: sidebar + main */
  }
}
```

You can also make a single item span multiple columns:

```css
.featured {
  grid-column: span 2;
}
```

---

## Flexbox vs CSS Grid: Which Should I Use?

| Need | Best Choice |
|:-----|:------------|
| One row **or** one column (navbar, toolbar, button group) | **Flexbox** |
| Centering one item vertically and horizontally | **Flexbox** (or `display: grid; place-items: center;`) |
| Rows **and** columns together (photo gallery, product cards, page layout) | **CSS Grid** |

Note
{: .label .label-blue }
Real websites use **both together**: CSS Grid for the outer page/card layout, and Flexbox inside each navbar or card!
