---
layout: page
title: Sources & Step Debugger
permalink: /devtools/sources-debugger/
nav_order: 4
---

# Sources Tab: Real Step-by-Step Debugging

Stop guessing with 15 `console.log("here 1")` statements! The **Sources** debugger lets you **freeze your JavaScript mid-execution** and inspect every variable live.

![Chrome DevTools Sources tab paused at breakpoint inside JobsPage.jsx with Watch, Scope, and Call Stack panels]({{ '/assets/images/devtools-sources-debugger.jpg' | relative_url }})

*(Click the image to zoom in full screen!)*

## 1. Set a Breakpoint
1. Press **`Ctrl + P`** inside DevTools and type a filename (e.g., `JobsPage.jsx`).
2. Click any **line number** in the gutter — a blue badge appears.
3. Trigger that action in the browser (click button / reload page). **Execution freezes right on that line!**

*(Tip: You can also write the keyword `debugger;` inside your JS code while developing, then remove it before committing!)*

## 2. Debugger Control Buttons

| Button / Key | Name | What It Does |
|:-------------|:-----|:-------------|
| **`F8`** | **Resume** | Continues running until the next breakpoint |
| **`F10`** | **Step Over** | Runs the current line and stops on the next line |
| **`F11`** | **Step Into** | Steps *inside* the function being called on this line |
| **`Shift + F11`** | **Step Out** | Finishes current function and returns to caller |

## 3. Panels to Watch While Paused
* **Scope:** Lists every local variable and its exact value right now.
* **Watch:** Pin custom expressions (like `tasks.length` or `user?.role`).
* **Call Stack:** Shows which functions led to this exact line (click any frame to jump up!).
* **Pause on uncaught exceptions** *(stop icon)*: Automatically freezes JavaScript at the exact line that crashed!
