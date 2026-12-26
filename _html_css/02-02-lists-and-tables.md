---
layout: page
title: Lists & Tables
permalink: /html-css/lists-and-tables/
nav_order: 2
parent: HTML Basics
---

# Lists & Tables

## Unordered Lists (`<ul>`) — Bullet Points

Use `<ul>` when the order of items does not matter (navigation menus, feature lists, shopping lists):

```html
<h2>Skills to Learn</h2>
<ul>
  <li>HTML</li>
  <li>CSS</li>
  <li>JavaScript</li>
</ul>
```

## Ordered Lists (`<ol>`) — Numbered Steps

Use `<ol>` when sequence matters (recipes, step-by-step instructions, rankings):

```html
<h2>Steps to Create a Webpage</h2>
<ol>
  <li>Create a folder</li>
  <li>Add an index.html file</li>
  <li>Write HTML and open it in a browser</li>
</ol>
```

### Nested Lists

Place a new `<ul>` or `<ol>` **inside** an `<li>` tag:

```html
<ul>
  <li>Frontend
    <ul>
      <li>HTML</li>
      <li>CSS</li>
    </ul>
  </li>
  <li>Backend
    <ul>
      <li>Python</li>
      <li>PostgreSQL</li>
    </ul>
  </li>
</ul>
```

---

## Tables (`<table>`)

Use tables strictly for **tabular data** (schedules, price comparisons, student marks) — **never** for page layouts.

```html
<table>
  <thead>
    <tr>
      <th>Student</th>
      <th>Course</th>
      <th>Score</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Anu Menon</td>
      <td>HTML &amp; CSS</td>
      <td>92</td>
    </tr>
    <tr>
      <td>Rahul Nair</td>
      <td>HTML &amp; CSS</td>
      <td>88</td>
    </tr>
  </tbody>
</table>
```

| Tag | Meaning |
|:----|:--------|
| `<table>` | Wraps the entire table |
| `<thead>` | Header row group |
| `<tbody>` | Main data rows group |
| `<tr>` | Table row |
| `<th>` | Header cell (bold and centered by default) |
| `<td>` | Regular data cell |

Note
{: .label .label-blue }
In HTML, `&` starts special character codes (entities). Write `&amp;` for `&`, `&lt;` for `<`, `&gt;` for `>`, and `&copy;` for `©`.

## Spanning Cells (Optional)

* `colspan="2"` merges 2 cells horizontally.
* `rowspan="2"` merges 2 cells vertically.

```html
<tr>
  <td colspan="2">Total Students</td>
  <td>2</td>
</tr>
```
