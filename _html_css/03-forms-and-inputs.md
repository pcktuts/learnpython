---
layout: page
title: Forms & Inputs
permalink: /html-css/forms-and-inputs/
nav_order: 4
---

# Forms & Inputs

Forms let users send data to a website — login screens, sign-up pages, search bars, and contact forms.

## A Complete Beginner Form

```html
<form action="/submit" method="post">
  <div>
    <label for="full-name">Full Name</label>
    <input
      type="text"
      id="full-name"
      name="full_name"
      placeholder="Anu Menon"
      required
    >
  </div>

  <div>
    <label for="email">Email</label>
    <input
      type="email"
      id="email"
      name="email"
      placeholder="anu@example.com"
      required
    >
  </div>

  <div>
    <label for="password">Password</label>
    <input
      type="password"
      id="password"
      name="password"
      minlength="8"
      required
    >
  </div>

  <div>
    <label for="course">Course</label>
    <select id="course" name="course">
      <option value="">-- Choose one --</option>
      <option value="html-css">HTML &amp; CSS</option>
      <option value="python">Python</option>
      <option value="postgresql">PostgreSQL</option>
    </select>
  </div>

  <div>
    <label for="message">Message</label>
    <textarea id="message" name="message" rows="4" placeholder="Write your message..."></textarea>
  </div>

  <div>
    <input type="checkbox" id="terms" name="terms" required>
    <label for="terms">I agree to the terms</label>
  </div>

  <button type="submit">Register</button>
</form>
```

---

## Key Attributes Explained

| Attribute | Purpose |
|:----------|:--------|
| `for` on `<label>` | Must match the input's `id` — clicking the label focuses the input (essential for accessibility!) |
| `name` | Key name used when the form data is sent |
| `placeholder` | Faint hint text inside an empty field (never replaces `<label>`) |
| `required` | Browser blocks submit if empty |
| `minlength` / `maxlength` | Minimum / maximum characters allowed |
| `min` / `max` | Minimum / maximum numeric value |

## Useful `<input>` Types

| `type` | Behavior |
|:-------|:---------|
| `text` | Single-line plain text |
| `email` | Checks for a valid email format |
| `password` | Hides characters as dots |
| `number` | Numeric input (`min`, `max`, `step`) |
| `date` | Browser date picker |
| `radio` | Pick **one** option (share the same `name`) |
| `checkbox` | Pick **zero, one, or many** options |
| `file` | File upload selector |

### Radio Button Example

```html
<fieldset>
  <legend>Preferred Batch</legend>
  <label><input type="radio" name="batch" value="morning" checked> Morning</label>
  <label><input type="radio" name="batch" value="evening"> Evening</label>
</fieldset>
```

Best practice
{: .label .label-green }
Use `<button type="submit">` instead of `<input type="submit">`, and always group radio buttons inside `<fieldset>` + `<legend>`.
