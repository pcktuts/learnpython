---
layout: page
title: Units & Specificity
permalink: /html-css/units-and-specificity/
nav_order: 2
parent: CSS Basics
---

# CSS Units & Specificity

Choosing the right CSS unit is the secret to layouts that scale smoothly across screens.

## Common CSS Units

| Unit | Type | Relative To | Best For |
|:-----|:-----|:------------|:---------|
| `px` | Fixed | Screen CSS pixels | Borders (`1px`), small shadows |
| `%` | Relative | Parent element's size | Fluid widths (`width: 100%`) |
| `rem` | Relative | Root `<html>` font size (default `16px`) | Font sizes, padding, gaps, margins |
| `em` | Relative | Current element's font size | Button padding scaling with text |
| `vw` / `vh` | Viewport | 1% of browser width / height | Full-height heroes (`min-height: 100vh`) |
| `fr` | Grid only | Remaining free space | CSS Grid columns (covered soon!) |

```css
/* Default 1rem = 16px */
h1 { font-size: 2rem; }       /* 32px */
p  { font-size: 1rem; }       /* 16px */
.small { font-size: 0.875rem; } /* 14px */

.hero {
  min-height: 60vh;           /* 60% of the visible screen height */
}
```

Tip
{: .label .label-green }
Use `rem` instead of `px` for font sizes — if a user increases their browser's default font size for readability, your entire site scales respectfully.

---

## How the Cascade & Specificity Work

When two CSS rules target the same element, the browser decides which wins using:

1. **Inline styles** (`style="..."`) — strongest
2. **ID selectors** (`#header`)
3. **Class / pseudo-class selectors** (`.card`, `:hover`)
4. **Element selectors** (`p`, `h1`) — weakest
5. **Tie-breaker:** The rule declared **later** in the CSS file wins.

```css
p { color: black; }             /* Specificity: element */
.intro { color: green; }        /* Specificity: class (WINS over p) */
#first-para { color: purple; }  /* Specificity: ID (WINS over .intro) */
```

```html
<p id="first-para" class="intro">I will be purple.</p>
```

### Inheritance

Some properties (like `color`, `font-family`, `line-height`) are **inherited** by child elements automatically — set them once on `body` instead of repeating them everywhere. Properties like `border`, `margin`, and `padding` are **not** inherited.

Warning
{: .label .label-red }
Avoid using `!important` to fix styling conflicts. It breaks the natural cascade and makes CSS hard to maintain — adjust your selector specificity or order instead.
