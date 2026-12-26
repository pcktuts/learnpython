---
layout: page
title: Intro to Tailwind & Bootstrap
permalink: /html-css/css-frameworks/
nav_order: 14
---

# CSS Frameworks: Tailwind CSS vs Bootstrap

Once you understand plain HTML, the Box Model, Flexbox, CSS Grid, and media queries, **CSS frameworks** help you build real full-stack apps much faster.

> **Important:** Don't jump into a framework *before* learning plain CSS. Frameworks are shortcuts for CSS you already understand.

---

## Tailwind CSS vs Bootstrap (Which Is Better?)

| Aspect | **Tailwind CSS** | **Bootstrap 5** |
|:-------|:-----------------|:----------------|
| **Approach** | **Utility-first** (small classes like `flex`, `p-6`, `md:grid-cols-3`) | **Component-first** (pre-built classes like `.card`, `.btn-primary`, `.navbar`) |
| **Learning value** | Directly reinforces the real CSS you just learned | Hides CSS behind pre-styled components |
| **Customizing designs** | Effortless — sites don't look "cookie-cutter" | Harder — requires overriding default styles |
| **Popularity in modern full-stack** | **Top choice** for React, Next.js, Vue, Django, FastAPI, Laravel | Common for quick admin panels & legacy projects |
| **Zero-config speed** | Play CDN for learning; build step for production | One `<link>` tag + JS bundle gives working modals/dropdowns |

### Which Should You Pick for a Full-Stack Course?
* **Choose Tailwind CSS** as your primary framework — it matches modern full-stack job requirements and builds straight on top of Flexbox, Grid, spacing, and mobile-first breakpoints (`sm:`, `md:`, `lg:`).
* **Know Bootstrap basics** — it's still handy if you need a quick internal admin panel or hackathon prototype with pre-built modals, alerts, and tables.

---

## Same Card Built 3 Ways

### 1. Plain CSS (What You Learned)

```html
<article class="card">
  <h3>Python Course</h3>
  <p>Learn fundamentals step by step.</p>
  <a href="#" class="btn">Enroll</a>
</article>
```

```css
.card {
  max-width: 320px;
  padding: 1.5rem;
  border: 1px solid #e5e7eb;
  border-radius: 12px;
  background-color: #ffffff;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.05);
}

.btn {
  display: inline-block;
  margin-top: 1rem;
  padding: 0.5rem 1rem;
  border-radius: 8px;
  background-color: #2563eb;
  color: #ffffff;
  text-decoration: none;
}
```

### 2. Tailwind CSS (Utility-First)

Notice how every class maps directly to a CSS property you already know (`p-6` = padding, `rounded-xl` = border-radius, `md:grid-cols-3` = media query + grid):

```html
<!-- Quick learning setup: add this inside <head> (use npm/build step for production) -->
<script src="https://cdn.tailwindcss.com"></script>

<article class="max-w-xs rounded-xl border border-gray-200 bg-white p-6 shadow-sm">
  <h3 class="text-lg font-semibold text-gray-900">Python Course</h3>
  <p class="mt-2 text-gray-600">Learn fundamentals step by step.</p>
  <a
    href="#"
    class="mt-4 inline-block rounded-lg bg-blue-600 px-4 py-2 font-medium text-white hover:bg-blue-700"
  >
    Enroll
  </a>
</article>
```

### 3. Bootstrap 5 (Component-First)

```html
<!-- Add inside <head> -->
<link
  href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css"
  rel="stylesheet"
>

<div class="card shadow-sm" style="max-width: 20rem;">
  <div class="card-body">
    <h5 class="card-title">Python Course</h5>
    <p class="card-text text-muted">Learn fundamentals step by step.</p>
    <a href="#" class="btn btn-primary">Enroll</a>
  </div>
</div>
```

---

## Where to Go Next
1. Finish the [Responsive Portfolio Page]({{ '/html-css/responsive-portfolio/' | relative_url }}) and [Practice Problems]({{ '/html-css/practice-problems/' | relative_url }}) in **plain CSS first**.
2. When you start your JavaScript / React / Django / FastAPI project, pick up **Tailwind CSS** (reading its official docs will feel effortless because you already know the CSS behind every utility class!).
