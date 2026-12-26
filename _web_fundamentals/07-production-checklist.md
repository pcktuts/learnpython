---
layout: page
title: Production Checklist & Q&A
permalink: /web-fundamentals/production-checklist/
nav_order: 8
---

# Production Checklist & Interview Q&A

## Pre-Launch Checklist
- [ ] **HTTPS enabled** on both frontend and backend (no plain `http://` logins).
- [ ] **Secrets moved out of Git** (`.env` ignored, strong random `SECRET_KEY` set in host).
- [ ] **CORS locked down** to your exact production frontend domain (not `*`).
- [ ] **PostgreSQL port `5432` NOT public** (only accessible by your backend / private network).
- [ ] **Alembic migrations** run cleanly (`alembic upgrade head`).
- [ ] **Automated daily database backups** enabled.
- [ ] **SPA refresh fallback configured** (`vercel.json`, `_redirects`, or Nginx `try_files`).
- [ ] **`/health` endpoint** verified returning `200 {"status": "ok"}`.
- [ ] **Automated tests passing** (`pytest -v` + `npm run build` succeeds with zero errors).

---

## Top 6 Backend/Deployment Interview Questions

1. **What happens when you type a URL in the browser?**
   DNS lookup → TCP + TLS handshake → HTTP request → Reverse proxy → App server → DB query → HTTP response → Browser renders HTML/CSS/JS.
2. **Why do you bind to `0.0.0.0` in Docker/cloud instead of `127.0.0.1`?**
   `127.0.0.1` accepts connections only from inside the same container. `0.0.0.0` accepts forwarded traffic from the host/load balancer.
3. **What is the difference between a forward proxy and a reverse proxy?**
   A *forward* proxy hides/protects **clients** (e.g., corporate VPN). A *reverse* proxy sits in front of **servers** (e.g., Nginx handling HTTPS, routing, load balancing).
4. **Why does refreshing `/jobs/5` in React return 404 after deploying?**
   Because the server looks for a real file at `/jobs/5`. Add a rewrite rule sending unknown routes back to `index.html` so React Router handles them.
5. **What is a port number and why don't browsers show `:443`?**
   A port routes network traffic to a specific program on a server. Browsers assume `:80` for `http://` and `:443` for `https://` automatically.
6. **What is the difference between `401 Unauthorized` and `403 Forbidden`?**
   `401` = *"I don't know who you are"* (missing/invalid login token). `403` = *"I know who you are, but you don't have permission"* (e.g., candidate trying to post a job).
