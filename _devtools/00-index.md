---
layout: page
title: DevTools Overview
permalink: /devtools/
nav_order: 1
---

# Chrome DevTools (Web Inspector) — Complete Guide

Every frontend and full-stack developer spends hours every day inside **Chrome DevTools** — inspecting HTML/CSS, debugging JavaScript breakpoints, inspecting FastAPI API calls, and checking JWT tokens in `localStorage`.

## How to Open DevTools
* **Windows / Linux:** Press **`F12`** or **`Ctrl + Shift + I`** (or right-click anywhere → **Inspect**).
* **macOS:** Press **`Cmd + Option + I`**.
* **Mobile Preview (Device Toolbar):** Press **`Ctrl + Shift + M`** inside DevTools.

## The 5 Tabs You'll Use Every Single Day

| Tab | What It's For |
|:----|:--------------|
| **[Elements]({{ '/devtools/elements-and-css/' | relative_url }})** | Inspect DOM, edit HTML/CSS live, Box Model, Flex/Grid overlays |
| **[Console]({{ '/devtools/console-and-debugging/' | relative_url }})** | View JS errors, run live JS, inspect objects with `console.table` |
| **[Sources]({{ '/devtools/sources-debugger/' | relative_url }})** | Pause code on **breakpoints**, step line by line, inspect variables |
| **[Network]({{ '/devtools/network-tab/' | relative_url }})** | Inspect every FastAPI request/response, status code, JSON & CORS |
| **[Application]({{ '/devtools/application-storage/' | relative_url }})** | View, edit, or delete `localStorage`, `sessionStorage` & Cookies |

## Dock Position Tip
Click the **⋮** (three dots) at the top-right of DevTools to dock it on the **Right**, **Bottom**, or **Separate Window** (super handy on dual monitors!).
