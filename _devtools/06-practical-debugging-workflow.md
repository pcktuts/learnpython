---
layout: page
title: Practical Debugging Cheat Sheet
permalink: /devtools/debugging-cheat-sheet/
nav_order: 7
---

# Real-World Full-Stack Debugging Cheat Sheet

Stop guessing — go straight to the right DevTools tab for each common bug:

| Symptom | First Tab to Open | What to Check |
|:--------|:------------------|:--------------|
| **Blank white React screen** | **Console** | Red runtime error (`TypeError`, `ReferenceError`) + exact file & line |
| **CSS change didn't apply** | **Elements → Styles** | Crossed-out rule overridden by specificity, typo, or wrong file link |
| **Horizontal scrollbar on mobile** | **Elements + `Ctrl+Shift+M`** | Add `* { outline: 1px solid red; }` temporarily to spot overflowing box |
| **Data didn't save / wrong response** | **Network → Fetch/XHR** | Check Status (`401`/`403`/`404`/`422`/`500`) + Payload + Response tabs |
| **CORS error in Console** | **Network + Backend** | Confirm FastAPI `CORSMiddleware` lists your **exact** frontend origin (`http://localhost:5173`) |
| **User stays logged out after refresh** | **Application → Storage** | Check if `access_token` or auth Cookie is saved, not expired, and sent in `Authorization` header |
| **React state has weird value** | **Sources (Breakpoint)** | Pause inside handler/effect and inspect **Scope** variables line by line |
| **Slow API on mobile** | **Network → Throttling** | Switch to `Slow 3G` to verify loading spinners & disabled buttons |

## Golden Rule of Debugging
**Always verify the contract from left to right:**
1. **UI event fired?** (Sources breakpoint / Console)
2. **Exact HTTP request sent?** (Network → Payload & Headers)
3. **Backend returned expected status & JSON?** (Network → Response)
4. **React rendered it cleanly?** (Elements & Console)
