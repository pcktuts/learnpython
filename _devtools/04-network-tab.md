---
layout: page
title: Network Tab (API Debugging)
permalink: /devtools/network-tab/
nav_order: 5
---

# Network Tab: Debugging FastAPI Calls & CORS

Whenever your frontend says *"Failed to load"* or doesn't save data, open the **Network** tab **first**!

![Chrome DevTools Network tab filtering Fetch/XHR and inspecting FastAPI JSON response]({{ '/assets/images/devtools-network-tab.jpg' | relative_url }})

*(Click the image to zoom in full screen!)*

## 1. Filter Out Noise
Click **`Fetch/XHR`** so you see *only* your JSON API calls (hiding images, fonts, and CSS files).

## 2. Click Any Request & Check 4 Sub-Tabs

| Sub-Tab | What You Check |
|:--------|:---------------|
| **Headers** | Request URL, HTTP method (`POST`/`GET`), status code (`200`, `401`, `422`, `500`), `Authorization: Bearer ...` |
| **Payload** | Exact JSON body or query params (`?page=1&search=python`) your frontend **actually sent** |
| **Preview** | Collapsible tree view of JSON response from FastAPI |
| **Response** | Raw response text (including FastAPI's exact `422` validation error detail!) |

## 3. Power Features Developers Love
* **Copy as cURL:** Right-click a failing request → **Copy** → **Copy as cURL (bash)** to replay/share the exact bug with backend teammates!
* **Disable cache:** Check this while developing so stale CSS/JS never fools you.
* **Throttling dropdown (`No throttling` → `Slow 3G`):** Test how your **loading spinner** and error states behave on slow mobile internet!
* **Preserve log:** Keeps requests visible across redirects and login navigation.
