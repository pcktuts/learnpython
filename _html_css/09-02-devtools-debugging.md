---
layout: page
title: Debugging with DevTools
permalink: /html-css/devtools-debugging/
nav_order: 13
---

# Debugging HTML & CSS with Browser DevTools

Every full-stack developer spends time figuring out *"why isn't my CSS working?"* or *"why is there a horizontal scrollbar on mobile?"* Browser **DevTools** solves these in seconds.

## Opening DevTools
* Right-click any element on your page → **Inspect** (or press **`F12`** / `Ctrl+Shift+I`).

## 5 DevTools Superpowers

| Feature | How to Use It | What It Solves |
|:--------|:--------------|:---------------|
| **Elements / Styles panel** | Click any tag and view applied CSS rules on the right | See crossed-out rules overridden by specificity |
| **Live editing** | Double-click a CSS value or toggle its checkbox | Test spacing/colors instantly before saving to `style.css` |
| **Box Model diagram** | Scroll to the bottom of the Styles panel | Spot surprise `margin`, `border`, or `padding` |
| **`:hov` state toggle** | Click `:hov` in Styles panel → check `:hover` or `:focus` | Inspect hover styles without holding the mouse over the element |
| **Flex / Grid badges** | Click the small `flex` or `grid` pill next to a tag in Elements | Visualize exact rows, columns, gaps, and alignment |

## Finding a Surprise Horizontal Scrollbar on Mobile

1. Switch to mobile view (**Toggle Device Toolbar**, `Ctrl+Shift+M`).
2. Temporarily paste this in your CSS (or a new DevTools style rule) to highlight every box's edge:
   ```css
   * {
     outline: 1px solid red;
   }
   ```
3. Look for whichever red box sticks out past the right edge (usually a fixed `width`, a wide `<table>` without `overflow-x: auto`, or an `<img>` missing `max-width: 100%`).
4. Remove the `outline` rule once fixed.

## Quick "Why Isn't My CSS Working?" Checklist
1. Did you **save** the file and refresh the browser (`Ctrl+Shift+R` hard refresh if cached)?
2. Does `<link rel="stylesheet" href="style.css">` match the exact filename and folder path?
3. Is there a typo in the class name (`.navbar` vs `.nav-bar`) or a missing semicolon `;` on the line above?
4. Is another rule overriding it (crossed out in DevTools Styles panel)?
5. Are you testing inside a `@media` query whose breakpoint width isn't currently matched?
