---
layout: page
title: DOM & Events
permalink: /javascript/dom-and-events/
nav_order: 6
---

# DOM Manipulation & Events

The **DOM** (Document Object Model) lets JavaScript read and update HTML elements on the page. Learning a small amount of DOM manipulation shows **why React is so helpful** — React automates all this manual updating!

## Minimal Example (`index.html` + `app.js`)

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>DOM Demo</title>
</head>
<body>
  <h1>Counter: <span id="count">0</span></h1>
  <button id="inc-btn">+1</button>

  <form id="task-form">
    <input id="task-input" type="text" placeholder="New task..." required>
    <button type="submit">Add</button>
  </form>
  <ul id="task-list"></ul>

  <script src="app.js"></script>
</body>
</html>
```

```javascript
// 1. Select elements
const countEl = document.querySelector("#count");
const incBtn = document.querySelector("#inc-btn");
const form = document.querySelector("#task-form");
const input = document.querySelector("#task-input");
const list = document.querySelector("#task-list");

// 2. Handle click event
let count = 0;
incBtn.addEventListener("click", () => {
  count += 1;
  countEl.textContent = count;
});

// 3. Handle form submit without refreshing the page
form.addEventListener("submit", (event) => {
  event.preventDefault(); // Stops browser page reload!

  const title = input.value.trim();
  if (!title) return;

  const li = document.createElement("li");
  li.textContent = title;
  list.appendChild(li);

  input.value = "";
});
```

### Key Takeaways (Carry Straight Into React)
* **`textContent`** safely sets plain text (avoid `innerHTML` with user input — prevents XSS attacks!).
* **`event.preventDefault()`** stops forms from reloading the page (used in React `onSubmit`!).
* Notice how quickly manual DOM syncing gets messy for larger apps — **React solves this** by re-rendering the UI automatically whenever state changes!

## Run & Test

Open `index.html` in VS Code with **Live Server** (`http://127.0.0.1:5500`), click **+1**, and submit a few tasks!
