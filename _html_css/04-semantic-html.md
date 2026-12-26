---
layout: page
title: Semantic HTML
permalink: /html-css/semantic-html/
nav_order: 5
---

# Semantic HTML

**Semantic** means "having meaning." Instead of wrapping everything in generic `<div>` tags, semantic tags clearly describe the role of each section.

## Why It Matters
* **Accessibility:** Screen readers let blind users jump straight to `<nav>` or `<main>`.
* **SEO:** Search engines understand your page structure better.
* **Readability:** Much easier for you (and teammates) to read and style.

## `<div>` Soup vs Semantic HTML

Bad practice
{: .label .label-red }
```html
<div class="top">
  <div class="menu">...</div>
</div>
<div class="content">
  <div class="post">...</div>
</div>
<div class="bottom">...</div>
```

Best practice
{: .label .label-green }
```html
<header>
  <nav aria-label="Primary">
    <a href="/">Home</a>
    <a href="/about.html">About</a>
    <a href="/contact.html">Contact</a>
  </nav>
</header>

<main>
  <section id="hero">
    <h1>Learn Web Design</h1>
    <p>Build responsive websites step by step.</p>
  </section>

  <section id="lessons">
    <h2>Latest Lessons</h2>

    <article>
      <h3>Understanding the Box Model</h3>
      <p>Every element on a webpage is a rectangular box.</p>
    </article>

    <article>
      <h3>Introduction to Flexbox</h3>
      <p>Align items in rows or columns effortlessly.</p>
    </article>
  </section>

  <aside>
    <h2>Quick Tip</h2>
    <p>Test your layout on mobile screens early.</p>
  </aside>
</main>

<footer>
  <p>&copy; 2026 LPM Tutorials</p>
</footer>
```

## Common Semantic Tags Cheat Sheet

| Tag | Meaning |
|:----|:--------|
| `<header>` | Top banner, logo, or intro area of a page or section |
| `<nav>` | Group of navigation links |
| `<main>` | Primary unique content of the page (use **once** per page) |
| `<section>` | Related thematic group of content (usually has a heading) |
| `<article>` | Self-contained item (blog post, product card, news story) |
| `<aside>` | Side content (tips, related links, sidebar) |
| `<footer>` | Bottom area (copyright, contact links) |
| `<figure>` + `<figcaption>` | Image or diagram with a visible caption |
| `<div>` / `<span>` | Non-semantic wrappers — still fine when you only need a styling hook (`<div>` is block, `<span>` is inline) |
