---
layout: page
title: How the Web Works
permalink: /html-css/how-the-web-works/
nav_order: 2
---

# How the Web Works

When you type a website address (like `https://example.com`) into a browser, two things talk to each other:

1. **Browser (Client):** Chrome, Firefox, Edge, or Safari on your phone or laptop. It *requests* pages and *draws* them on screen.
2. **Server:** A computer somewhere on the internet that stores the website files and *sends* them back.

```text
Browser  --- HTTP Request ("Give me index.html") --->  Server
Browser  <-- Response (HTML, CSS, JS, images)   ---   Server
```

## The 3 Core Web Technologies

Think of building a webpage like building a house:

| Technology | Full Name | Role | House Analogy |
|:-----------|:----------|:-----|:--------------|
| **HTML** | HyperText Markup Language | Structure and content | Bricks, walls, doors |
| **CSS** | Cascading Style Sheets | Colors, fonts, spacing, layout | Paint, tiles, furniture |
| **JavaScript** | JavaScript | Interactivity and logic | Electricity, switches, locks |

In this section, we focus on mastering **HTML** and **CSS** up to **responsive design** (making one website look great on phones, tablets, and desktops).

## Setting Up Your Practice Folder

Create this simple folder structure for your exercises:

```text
web-practice/
├── index.html
├── style.css
└── images/
    └── profile.jpg
```

* **`index.html`** is the default home page name every browser and server looks for.
* Always use **lowercase filenames with hyphens** instead of spaces (use `about-us.html`, not `About Us.html`).
* In **VS Code**, right-click `index.html` and click **Open with Live Server** to preview your page at `http://127.0.0.1:5500`.

Note
{: .label .label-blue }
You don't need any server or installer to learn HTML & CSS. Even double-clicking an `.html` file opens it in your browser!
