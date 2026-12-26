---
layout: page
title: Ports, HTTP & HTTPS
permalink: /web-fundamentals/ports-protocols-and-https/
nav_order: 4
---

# What Is a Port Number? (HTTP & HTTPS Explained)

## Simple Analogy: Building & Apartment Number

* **IP Address** = The street address of a **building** (one server/computer).
* **Port Number** (`0`–`65535`) = The **apartment/door number** inside that building (which running program should receive the message!).

That's why your laptop can run **3 different apps at the same time** without clashing:

![What Is a Port Number building and apartment analogy diagram with LPM watermark]({{ '/assets/images/web-ports-https.svg' | relative_url }})

## Ports Every Full-Stack Developer Knows

| Port | Default For |
|:-----|:------------|
| **`80`** | **HTTP** (unencrypted web — browser hides `:80` automatically!) |
| **`443`** | **HTTPS** (encrypted web — browser hides `:443` automatically!) |
| **`22`** | **SSH** (secure remote terminal login to Linux servers) |
| **`5432`** | **PostgreSQL** database |
| **`6379`** | **Redis** cache / queue |
| **`3000` / `5173`** | Node.js / React / Vite frontend dev servers |
| **`8000`** | FastAPI / Django / Python backend dev servers |

*(When two programs try to use the **same** port, you get `Address already in use` — stop the old process or pick another port like `--port 8001`!)*

---

## HTTP vs HTTPS (Why the Padlock Matters)

| Feature | `http://` (Port 80) | `https://` (Port 443) |
|:--------|:--------------------|:----------------------|
| **Encryption** | **Plain text** (passwords/JWTs can be read on public Wi-Fi!) | **Encrypted** with TLS/SSL |
| **Server Identity** | Anyone can spoof it | Verified by a Certificate Authority (CA) |
| **Cost** | Free | **Free** with **Let's Encrypt** (or automatic on Vercel/Render/Cloudflare!) |

Best practice
{: .label .label-green }
**Never** deploy login or JWT auth over plain `http://` in production. Always use **`https://`** (and redirect HTTP → HTTPS).

## Check Which Program Uses a Port

**Windows (PowerShell):**
```powershell
netstat -ano | findstr :8000
```

**Linux / macOS:**
```bash
lsof -i :8000
```
