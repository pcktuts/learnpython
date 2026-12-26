---
layout: page
title: Elements & Live CSS Editing
permalink: /devtools/elements-and-css/
nav_order: 2
---

# Elements Tab: Inspect HTML & Edit CSS Live

![Chrome DevTools Elements tab inspecting HireTrack button with Styles pane and Box Model diagram]({{ '/assets/images/devtools-elements-css.jpg' | relative_url }})

*(Click the image to zoom in full screen!)*

## 1. Pick Any Element on the Page
* Click the **Inspect cursor icon** (`Ctrl + Shift + C`) at the top-left of DevTools, then hover/click any button, card, or heading on the page.
* Chrome jumps straight to that HTML node inside the **DOM Tree**.

## 2. Live Edit CSS in the **Styles** Pane
* Click any CSS value (like `padding: 10px 20px;`) and type a new value — use **↑ / ↓** arrow keys to nudge by `1px` (`Shift + ↑` for `10px`).
* Uncheck any property's checkbox to temporarily disable it and see what breaks.
* Notice **crossed-out rules**: those were overridden by a higher-specificity selector!
* Click **`:hov`** to force `:hover`, `:focus`, or `:active` states while inspecting colors.

> **Important:** Live edits in DevTools reset when you refresh the page! Once it looks right, copy the CSS change back into your `style.css` or Tailwind class.

## 3. Box Model Diagram & Flex/Grid Overlays
* Scroll to the bottom of the **Styles** pane to see exact **margin (orange), border (yellow), padding (green), and content (blue)** pixel sizes.
* Click the small **`flex`** or **`grid`** badge next to a container in the DOM tree to draw exact rows, columns, and gap overlays directly on screen!

## 4. Test Responsive Design (`Ctrl + Shift + M`)
* Click the **Toggle Device Toolbar** icon to preview phone (`360px`), tablet (`768px`), and desktop (`1280px+`) widths cleanly.
