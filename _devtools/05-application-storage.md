---
layout: page
title: Application Tab (Storage)
permalink: /devtools/application-storage/
nav_order: 6
---

# Application Tab: `localStorage`, `sessionStorage` & Cookies

Use the **Application** tab to inspect, edit, or wipe data stored inside the browser — especially **JWT tokens**, theme preferences, and login cookies.

![Chrome DevTools Application tab inspecting localStorage keys and JWT tokens]({{ '/assets/images/devtools-application-storage.jpg' | relative_url }})

*(Click the image to zoom in full screen!)*

## Browser Storage Comparison

| Storage | Persists After Closing Tab? | Max Size | Sent Automatically to Server? | Common Use |
|:--------|:----------------------------|:---------|:------------------------------|:-----------|
| **`localStorage`** | ✅ Yes (until cleared) | ~5 MB | ❌ No | Theme (`dark`/`light`), demo JWT token |
| **`sessionStorage`** | ❌ No (cleared on tab close) | ~5 MB | ❌ No | Temporary multi-step form draft |
| **Cookies** | Depends on `Expires`/`Max-Age` | ~4 KB | ✅ **Yes** (per domain) | **`HttpOnly` secure auth sessions!** |

## Common Tasks in the Application Tab
1. **Inspect JWT token:** Expand **Local storage** → `http://localhost:5173` → copy `access_token` (paste into [jwt.io](https://jwt.io/) to decode its `sub`, `role`, and `exp`!).
2. **Test logged-out state:** Select `access_token` → press **`Delete`** → refresh page (`F5`).
3. **Inspect Cookies:** Check `HttpOnly` (blocks JS XSS theft!), `Secure` (HTTPS only), and `SameSite` (`Lax`/`Strict` CSRF defense).
4. **Reset everything cleanly:** Click **Storage** → **Clear site data** when a cached state feels stuck.

Warning
{: .label .label-red }
Never store passwords or sensitive secrets in `localStorage` — any JavaScript running on the page (including XSS scripts) can read `localStorage`!
