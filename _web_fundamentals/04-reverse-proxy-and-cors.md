---
layout: page
title: Reverse Proxy, Nginx & CORS
permalink: /web-fundamentals/reverse-proxy-and-cors/
nav_order: 5
---

# Reverse Proxy (Nginx) & Production Architecture

In development you run `vite dev` on `:5173` and `fastapi dev` on `:8000`. In **production**, users should **never** type `:8000` in their browser — they just visit **`https://hiretrack.app`**!

## What a Reverse Proxy Does

A **reverse proxy** (like **Nginx**, **Caddy**, or **Cloudflare**) sits in front of your app on public ports **`80` / `443`**:

![Reverse Proxy Nginx and Production Deployment architecture diagram with LPM watermark]({{ '/assets/images/web-reverse-proxy-deployment.svg' | relative_url }})

### 4 Huge Benefits
1. **Clean URLs:** No `:8000` or `:3000` in user URLs.
2. **One place for HTTPS:** Nginx handles TLS certificates (Let's Encrypt / Certbot) cleanly.
3. **Database stays private:** Port `5432` is **never** exposed to the public internet!
4. **Bonus — eliminates CORS issues:** If React (`/`) and FastAPI (`/api`) share the **exact same origin** (`https://hiretrack.app`), browsers treat them as same-origin requests!

## Minimal `nginx.conf` Example

```nginx
server {
    listen 80;
    server_name hiretrack.app;

    # 1. Serve built React SPA
    root /var/www/hiretrack/dist;
    index index.html;

    location / {
        try_files $uri /index.html;
    }

    # 2. Proxy API requests to FastAPI
    location /api/ {
        proxy_pass http://127.0.0.1:8000/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

Note
{: .label .label-blue }
**`proxy_set_header`** passes the user's real IP and protocol (`https`) to FastAPI — otherwise your logs would show every request coming from `127.0.0.1`!

## Also Good to Know: Dev Server vs Production Server
* **Never run `fastapi dev`** or `npm run dev` in production!
* **Backend production:** `fastapi run app/main.py --host 0.0.0.0 --port 8000` (or `gunicorn` + `uvicorn` workers).
* **Frontend production:** `npm run build` outputs static HTML/CSS/JS inside `dist/` (super fast, served by Nginx or a CDN).
