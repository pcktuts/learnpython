---
layout: page
title: Positioning & z-index
permalink: /html-css/positioning/
nav_order: 8
---

# CSS Positioning & `z-index`

By default, HTML elements follow **normal document flow** (blocks stack top to bottom). The `position` property lets you move elements precisely — essential for **sticky navbars**, **notification badges**, **dropdowns**, and **modals**.

## The 5 `position` Values

| Value | Behavior | Common Use Case |
|:------|:---------|:----------------|
| `static` | Default; ignores `top`, `right`, `bottom`, `left`, `z-index` | Normal elements |
| `relative` | Stays in flow; offset from its *own* spot. Creates anchor for `absolute` children | Parent wrapper for badges/tooltips |
| `absolute` | Removed from flow; positioned relative to nearest **positioned** ancestor (`relative`, `fixed`, `sticky`) | Badges, icons inside inputs, close buttons |
| `fixed` | Removed from flow; pinned to the **browser viewport** (doesn't move on scroll) | Floating chat buttons, modals, cookie bars |
| `sticky` | Normal until scrolled to a threshold (`top: 0`), then sticks inside its parent | Sticky header or table header |

---

## Example 1: Sticky Header

```css
.site-header {
  position: sticky;
  top: 0;
  z-index: 100;
  background-color: #111827;
}
```

## Example 2: Notification Badge (`relative` + `absolute`)

This is the most common real-world positioning pattern:

```html
<button class="icon-btn" type="button">
  Notifications
  <span class="badge">3</span>
</button>
```

```css
.icon-btn {
  position: relative; /* Anchor for the badge */
  padding: 0.65rem 1.25rem;
  border: none;
  border-radius: 8px;
  background-color: #1f2937;
  color: #ffffff;
}

.badge {
  position: absolute;
  top: -8px;
  right: -8px;
  min-width: 22px;
  height: 22px;
  padding: 0 6px;
  border-radius: 999px;
  background-color: #ef4444;
  color: #ffffff;
  font-size: 0.75rem;
  font-weight: 700;
  display: flex;
  align-items: center;
  justify-content: center;
}
```

## Example 3: Full-Screen Modal Overlay (`fixed`)

```css
.overlay {
  position: fixed;
  inset: 0; /* Shorthand for top: 0; right: 0; bottom: 0; left: 0; */
  background-color: rgba(0, 0, 0, 0.5);
  display: flex;
  justify-content: center;
  align-items: center;
  z-index: 1000;
}
```

---

## Understanding `z-index`

`z-index` controls which positioned element appears **on top** when elements overlap (higher number wins):

```css
.site-header { position: sticky; top: 0; z-index: 100; }
.dropdown    { position: absolute; z-index: 200; }
.modal       { position: fixed; z-index: 1000; }
```

Tip
{: .label .label-green }
`z-index` only works on positioned elements (`relative`, `absolute`, `fixed`, `sticky`) or Flex/Grid items. Use clean increments (`10`, `100`, `1000`) instead of `999999`.
