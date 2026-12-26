---
layout: page
title: Responsive Design
permalink: /html-css/responsive-design/
nav_order: 12
has_children: true
---

# Responsive Design

**Responsive design** means building **one** website that adapts smoothly to every screen size — mobile phones, tablets, laptops, and large monitors.

## 1. Always Add the Viewport Meta Tag

Without this line in `<head>`, mobile browsers pretend the screen is ~980px wide and shrink your page until the text is tiny:

```html
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

## 2. Make Images & Media Fluid

Prevent wide images from breaking out of mobile screens and causing horizontal scrolling:

```css
img,
video {
  max-width: 100%;
  height: auto;
  display: block;
}
```

## 3. Use Fluid Containers (Not Fixed Widths)

Bad practice
{: .label .label-red }
```css
.container {
  width: 1200px; /* Causes horizontal scroll on phones! */
}
```

Best practice
{: .label .label-green }
```css
.container {
  width: 90%;
  max-width: 1100px;
  margin: 0 auto;
}
```

---

## 4. Mobile-First Media Queries

Write your **base CSS for mobile first** (single column, clean stacking). Then use `@media (min-width: ...)` to enhance the layout as screens get wider:

```css
/* Mobile default (below 768px) */
.layout {
  display: grid;
  grid-template-columns: 1fr;
  gap: 1rem;
}

.navbar {
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
}

/* Tablet and up */
@media (min-width: 768px) {
  .layout {
    grid-template-columns: 1fr 1fr;
  }

  .navbar {
    flex-direction: row;
    justify-content: space-between;
    align-items: center;
  }
}

/* Desktop and up */
@media (min-width: 1024px) {
  .layout {
    grid-template-columns: repeat(3, 1fr);
    gap: 1.5rem;
  }
}
```

### Common Breakpoints

| Screen Type | Typical `min-width` |
|:------------|:--------------------|
| **Mobile** | Default (no media query needed) |
| **Tablet** | `768px` |
| **Laptop / Desktop** | `1024px` |
| **Wide Monitor** | `1280px` |

---

## 5. Fluid Typography with `clamp()`

`clamp(min, preferred, max)` smoothly scales font sizes between a minimum and maximum without writing extra media queries:

```css
h1 {
  font-size: clamp(1.75rem, 4vw, 3rem);
}

p {
  font-size: clamp(1rem, 1.5vw, 1.125rem);
}
```

## 6. How to Test Responsiveness in Browser DevTools

1. Open your page in Chrome, Edge, or Firefox.
2. Press **`F12`** (or right-click → **Inspect**).
3. Click the **Toggle Device Toolbar** icon (phone/tablet icon, or press `Ctrl+Shift+M`).
4. Resize the viewport slowly from **`320px`** to **`1440px`**.

### Quick Responsive Checklist
* Zero horizontal scrolling at `320px`–`375px` phone widths?
* Text is readable without zooming (`>= 16px` body text)?
* Buttons and links are large enough to tap comfortably on touch screens?
* Images scale down cleanly with `max-width: 100%`?
* Navigation wraps or stacks neatly on small screens?
