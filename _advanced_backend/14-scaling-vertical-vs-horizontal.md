---
layout: page
title: Vertical vs Horizontal Scaling
permalink: /advanced-backend/scaling/
nav_order: 15
---

# Scaling: Vertical (Scale Up) vs Horizontal (Scale Out)

![Vertical scaling vs horizontal scaling architecture diagram with load balancer, stateless FastAPI servers, shared Redis, and Postgres read replicas with LPM watermark]({{ '/assets/images/sys-scaling.svg' | relative_url }})

## Side-by-Side Comparison

| Factor | Vertical Scaling (*Scale Up*) | Horizontal Scaling (*Scale Out*) |
|:-------|:-----------------------------|:---------------------------------|
| **How it works** | Upgrade 1 server (4 GB → 64 GB RAM, more CPU) | Add more identical servers behind a **Load Balancer** |
| **Code changes** | **None** | App must be **stateless**! |
| **Upper limit** | Hits physical hardware ceiling & gets very expensive | Scales practically indefinitely |
| **Fault tolerance** | **Single point of failure** (reboot = downtime) | **High availability** (if #1 crashes, #2 and #3 keep serving!) |
| **Best for** | Early MVPs & PostgreSQL primary node | Stateless **FastAPI** APIs, Celery workers, Redis reads |

---

## The #1 Rule for Horizontal Scaling: Be **Stateless**!

If a user's login request lands on **Server #1** and their next request lands on **Server #2**, Server #2 must be able to serve it identically!

| ❌ Breaks Horizontal Scaling (Stateful) | ✅ Scales Horizontally (Stateless) |
|:---------------------------------------|:----------------------------------|
| Saving sessions in a Python `dict` | **JWT tokens** or shared **Redis** session store |
| Rate limits in local memory | Shared **Redis** counters (Demo 5!) |
| Saving uploaded resumes to `./uploads/` disk | **Object storage** (AWS S3 / Cloudflare R2) |

## Scaling Your Database Too (Read Replicas!)
1. **First** add proper **indexes** (100× cheaper than bigger servers!).
2. **Second** add **Redis caching** for repeated read queries (Demo 2!).
3. **Third** scale **vertically** for the PostgreSQL primary write node.
4. **Fourth** add **PostgreSQL Read Replicas** — send `INSERT`/`UPDATE`/`DELETE` to **Primary**, and heavy `SELECT` traffic to **Replicas**.
