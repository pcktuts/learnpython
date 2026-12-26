---
layout: page
title: Deploying Frontend & Backend
permalink: /web-fundamentals/deploying-frontend-and-backend/
nav_order: 7
---

# How to Deploy Frontend, Backend & Database

You have **two great paths** to put a full-stack app (**React + FastAPI + PostgreSQL**) live on the internet.

---

## Option A: Managed Cloud Platforms *(Easiest — Great First Deploy!)*

No Linux server maintenance required; pushes to GitHub auto-deploy with **free HTTPS**:

```text
GitHub Repo
  ├── /frontend  ──►  Vercel or Netlify      (https://hiretrack.app)
  └── /backend   ──►  Render or Railway      (https://api.hiretrack.app)
                           │
                           ▼
                      Managed PostgreSQL     (Render / Neon / Supabase)
```

### Step 1: Deploy PostgreSQL
1. Create a PostgreSQL instance on **Neon**, **Supabase**, or **Render Postgres**.
2. Copy its **External/Pooled Connection URL** (make sure it starts with `postgresql+psycopg://...` for SQLAlchemy 2.0 + `psycopg`).

### Step 2: Deploy FastAPI Backend (Render / Railway)
1. Connect your GitHub repo and set **Root Directory** to `backend`.
2. **Build Command:**
   ```bash
   pip install -r requirements.txt
   ```
3. **Start Command** *(runs migrations first, then binds to platform `$PORT` on `0.0.0.0`!)*:
   ```bash
   alembic upgrade head && fastapi run app/main.py --host 0.0.0.0 --port $PORT
   ```
4. Add **Environment Variables**: `DATABASE_URL`, `SECRET_KEY`, `ALLOWED_ORIGINS=https://hiretrack.app`.
5. Verify `https://api.hiretrack.app/health` returns `{"status": "ok"}`.

### Step 3: Deploy React Frontend (Vercel / Netlify)
1. Connect your GitHub repo and set **Root Directory** to `frontend`.
2. **Build Command:** `npm run build` · **Output Directory:** `dist`.
3. Add **Environment Variable:** `VITE_API_URL=https://api.hiretrack.app`.
4. Add SPA rewrite rule (so refreshing `/jobs/1` doesn't return 404!):
   - On **Vercel**, create `frontend/vercel.json`:
     ```json
     {
       "rewrites": [{ "source": "/(.*)", "destination": "/index.html" }]
     }
     ```
   - On **Netlify**, create `frontend/public/_redirects`:
     ```text
     /*  /index.html  200
     ```

### Step 4: Connect Your Custom Domain
In your DNS provider (e.g., Cloudflare):
* `hiretrack.app` → record shown by **Vercel/Netlify** (`A` or `CNAME`).
* `api.hiretrack.app` → `CNAME` pointing to your **Render/Railway** backend hostname.
* HTTPS certificates are issued automatically within minutes!

---

## Option B: Single VPS + Docker Compose *(Best for Deeper DevOps Control)*

1. Rent an Ubuntu VPS (DigitalOcean, Hetzner, AWS EC2, Linode).
2. Point DNS **`A` record** `hiretrack.app` → your VPS public IP.
3. Install Docker & run `docker compose up -d --build` (see [Docker & Deploy]({{ '/main-project/docker-and-deployment/' | relative_url }})).
4. Place **Nginx + Certbot** (or **Caddy** for zero-config auto-HTTPS) on ports `80`/`443` proxying `/` → frontend and `/api` → backend.
5. Enable firewall (`ufw allow 22,80,443/tcp`) — **keep port `5432` closed to the internet**!
