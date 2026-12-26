---
layout: page
title: Volumes & Networking
permalink: /docker/volumes-and-networking/
nav_order: 5
---

# Docker Volumes & Networking

## 1. Why Containers Lose Data (And How Volumes Fix It!)

A container's writable filesystem is **temporary (ephemeral)** — running `docker rm` wipes everything created inside it. Attach a **named volume** so PostgreSQL data lives safely outside the container:

```bash
docker run -d --name pg \
  -e POSTGRES_PASSWORD=postgres \
  -v pgdata:/var/lib/postgresql/data \
  postgres:16-alpine
```

| Mount Type | Syntax | Best For |
|:-----------|:-------|:---------|
| **Named Volume** | `-v pgdata:/var/lib/postgresql/data` | **Databases** (Docker manages storage safely) |
| **Bind Mount** | `-v ${PWD}:/app` | **Local dev** live reload (mirrors your laptop folder inside container) |

---

## 2. Port Mapping (`-p host:container`)

* **`-p 8080:8000`** means: traffic hitting **your laptop's port `8080`** forwards into **the container's port `8000`**.
* **Critical rule:** Inside the container, your server **MUST bind to `0.0.0.0`** (not `127.0.0.1`), otherwise Docker cannot forward traffic into it!

## 3. Container-to-Container DNS (Classic Beginner Bug!)

Inside a Docker network, **`localhost` means the container itself**, NOT another container!

| Running Where? | `DATABASE_URL` Host |
|:---------------|:--------------------|
| FastAPI on **your laptop** (DB in Docker) | `localhost:5432` |
| FastAPI **inside Docker Compose** (DB service named `db`) | **`db:5432`** |
