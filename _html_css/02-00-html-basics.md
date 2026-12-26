---
layout: page
title: HTML Basics
permalink: /html-css/html-basics/
nav_order: 3
has_children: true
---

# HTML Basics

**HTML** uses **tags** wrapped in angle brackets (`<` and `>`) to tell the browser what each piece of content is.

## Anatomy of an HTML Element

```html
<p class="intro">Hello, World!</p>
```

* **`<p>`** — Opening tag
* **`class="intro"`** — Attribute (`name="value"`), adds extra info to the tag
* **`Hello, World!`** — Content
* **`</p>`** — Closing tag

Some tags (like `<img>`, `<br>`, `<hr>`, `<input>`) are **void elements** — they have no content and no closing tag.

---

## Your First HTML Page

Save this as `index.html` and open it in your browser (tip: in VS Code, type `!` and press `Tab` to auto-generate this boilerplate):

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>My First Webpage</title>
</head>
<body>
  <h1>Hello, Web!</h1>
  <p>This is my very first HTML page.</p>
</body>
</html>
```

| Part | Purpose |
|:-----|:--------|
| `<!DOCTYPE html>` | Tells the browser to use modern HTML5 |
| `<html lang="en">` | Root element; `lang` helps screen readers and search engines |
| `<head>` | Page info *not* shown on the canvas (title, CSS links, metadata) |
| `<meta charset="UTF-8">` | Supports all characters including Malayalam and emojis |
| `<meta name="viewport" ...>` | **Required** for responsive design on mobile devices |
| `<title>` | Text shown in the browser tab |
| `<body>` | Everything visible on the webpage |

---

## Headings, Paragraphs & Text Formatting

```html
<h1>Main Page Title (use once per page)</h1>
<h2>Section Heading</h2>
<h3>Sub-section Heading</h3>
<h4>Smaller Heading</h4>
<h5>Even Smaller</h5>
<h6>Smallest Heading</h6>

<p>
  HTML lets you mark text as <strong>important (bold)</strong>
  or <em>emphasized (italic)</em>.
</p>

<hr>

<p>
  Line one<br>
  Line two after a line break
</p>

<!-- This is a comment. Browsers ignore it completely. -->
```

Best practice
{: .label .label-green }
Use heading tags (`<h1>` to `<h6>`) for document structure, **not** just to make text bigger. We will use CSS to control font sizes!

---

## Whitespace Rule

HTML collapses multiple spaces and line breaks into a **single space**. Use `<p>` tags for separate paragraphs and CSS margins for spacing — never chain `<br><br><br>` to create empty space.
