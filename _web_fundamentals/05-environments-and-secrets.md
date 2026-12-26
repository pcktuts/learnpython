---
layout: page
title: Environments, Secrets & Logs
permalink: /web-fundamentals/environments-and-secrets/
nav_order: 6
---

# Environments, Secrets, Health Checks & Logs

Real teams **never** test unfinished code directly on live users' data. Apps run in separate **environments**:

| Environment | Purpose | Database |
|:------------|:--------|:---------|
| **Development (`dev`)** | Your laptop while coding | Local PostgreSQL / Docker DB |
| **Staging (`staging`)** | Dress-rehearsal matching prod | Separate staging DB with test data |
| **Production (`prod`)** | Live users | Managed PostgreSQL with daily backups |

---

## Managing Secrets Safely

1. **Locally:** Put secrets in `.env` and add `.env` to `.gitignore` **before** your first commit!
2. **In production:** Enter secrets in your host's **Environment Variables** dashboard (Vercel, Render, Railway, GitHub Secrets) — never upload `.env` files to GitHub.
3. **Always commit `.env.example`** with placeholder keys so teammates know what variables the app needs:
   ```text
   DATABASE_URL=postgresql+psycopg://user:pass@host:5432/dbname
   SECRET_KEY=replace-with-64-char-random-string
   ALLOWED_ORIGINS=https://hiretrack.app
   ```
4. **Generate strong secret keys** with Python:
   ```bash
   python -c "import secrets; print(secrets.token_hex(32))"
   ```

Warning
{: .label .label-red }
Anything prefixed with `VITE_` in React (like `VITE_API_URL`) is **bundled publicly into browser JavaScript**. **NEVER** put database passwords, `SECRET_KEY`, or private API keys in frontend `.env` files!

---

## Health Checks & Logging

* Expose a lightweight **`GET /health`** endpoint returning `{"status": "ok"}` so cloud platforms and load balancers know your API is alive (and can auto-restart if it crashes).
* Write clear **structured logs** (method, path, status, duration, errors) — **never** log passwords, JWT tokens, or credit card numbers!
* Set **backups**: enable automated daily backups on your PostgreSQL database before launching to real users.
