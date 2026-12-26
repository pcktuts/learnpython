---
layout: page
title: Colors & Typography
permalink: /html-css/colors-and-typography/
nav_order: 1
parent: CSS Basics
---

# Colors & Typography

Good typography and clean color contrast immediately make a beginner site look professional.

## Color Formats in CSS

| Format | Example | Notes |
|:-------|:--------|:------|
| **Named color** | `tomato`, `white`, `navy` | Easy for quick tests |
| **Hex** | `#2563eb`, `#111827`, `#fff` | Most common format |
| **RGB / RGBA** | `rgb(37, 99, 235)`, `rgba(0, 0, 0, 0.5)` | `a` = opacity (`0` transparent to `1` solid) |
| **HSL** | `hsl(221, 83%, 53%)` | Hue, Saturation, Lightness — easy to tweak shades |

```css
body {
  color: #1f2937;            /* Text color */
  background-color: #f9fafb; /* Page background */
}

.highlight {
  background-color: rgba(37, 99, 235, 0.12);
}
```

---

## Readable Typography Basics

```css
body {
  /* Font stack with fallbacks */
  font-family: system-ui, -apple-system, "Segoe UI", Roboto, sans-serif;
  font-size: 1rem;      /* Usually 16px */
  line-height: 1.6;     /* Comfortable vertical spacing */
  color: #1f2937;
}

h1 {
  font-size: 2rem;
  font-weight: 700;     /* Bold (400 = normal, 700 = bold) */
  line-height: 1.2;
}

a {
  color: #2563eb;
  text-decoration: none;
}

a:hover {
  text-decoration: underline;
}

.subtitle {
  text-align: center;
  letter-spacing: 0.02em;
  text-transform: uppercase;
  font-size: 0.875rem;
}
```

## Using Google Fonts

Paste the `<link>` from [fonts.google.com](https://fonts.google.com/) inside `<head>` *before* your `style.css`:

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700&display=swap" rel="stylesheet">
<link rel="stylesheet" href="style.css">
```

Then use it in CSS with a fallback font:

```css
body {
  font-family: "Inter", system-ui, sans-serif;
}
```

Best practice
{: .label .label-green }
Limit your design to **1–2 fonts** and **1 main accent color** plus neutral grays. Always keep strong contrast between text and background (dark text on light background or vice versa).
