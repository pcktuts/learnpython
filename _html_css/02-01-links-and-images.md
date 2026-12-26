---
layout: page
title: Links & Images
permalink: /html-css/links-and-images/
nav_order: 1
parent: HTML Basics
---

# Links & Images

Webpages become a **web** when you connect them with links and enrich them with images.

## Links (`<a>` Anchor Tag)

The `href` attribute sets the destination URL:

```html
<!-- External website -->
<a href="https://developer.mozilla.org/">Learn on MDN</a>

<!-- Open in a new tab safely -->
<a href="https://developer.mozilla.org/" target="_blank" rel="noopener noreferrer">
  Open MDN in a new tab
</a>

<!-- Another page in the same folder -->
<a href="about.html">About Us</a>

<!-- Page inside a subfolder -->
<a href="pages/contact.html">Contact</a>

<!-- Go up one folder -->
<a href="../index.html">Back to Home</a>

<!-- Jump to a section on the same page -->
<a href="#contact">Jump to Contact</a>

<!-- Email and phone links -->
<a href="mailto:hello@example.com">Email us</a>
<a href="tel:+919876543210">Call us</a>
```

| Link Type | Example | When to Use |
|:----------|:--------|:------------|
| **Absolute URL** | `https://example.com/page` | External websites |
| **Relative path** | `about.html`, `images/logo.png` | Files inside your own project |
| **Fragment link** | `#contact` | Scrolling to an element with `id="contact"` |

---

## Images (`<img>`)

The `<img>` tag is a **void element** (no closing tag). Always include both `src` and `alt`:

```html
<!-- Local image inside your images/ folder -->
<img src="images/kochi.jpg" alt="Sunset over Kochi harbour" width="400" height="250">

<!-- External image URL -->
<img src="https://placehold.co/400x200" alt="Placeholder banner">
```

* **`src`:** Path or URL to the image file.
* **`alt`:** Text description shown if the image fails to load and read aloud by screen readers.
* **`width` / `height`:** Helps the browser reserve space before loading so the page does not jump.

Tip
{: .label .label-green }
If an image is purely decorative, use an empty alt attribute (`alt=""`) rather than skipping `alt`.

### Making an Image Clickable

Wrap the `<img>` inside an `<a>` tag:

```html
<a href="https://example.com">
  <img src="images/logo.png" alt="Go to home page" width="120">
</a>
```

## Common Image Formats

| Format | Best For |
|:-------|:---------|
| **WebP** | Modern default — small size and sharp quality |
| **JPG / JPEG** | Photographs |
| **PNG** | Screenshots, graphics needing transparent backgrounds |
| **SVG** | Icons and logos (scales infinitely without blurring) |
