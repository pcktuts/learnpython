---
layout: page
title: When to Use What?
permalink: /advanced-backend/when-to-use-what/
nav_order: 18
---

# Architecture Decision Guide: When to Use What?

![Complete production backend architecture diagram showing FastAPI, Redis, PostgreSQL, Celery, Beat, and RabbitMQ with LPM watermark]({{ '/assets/images/adv-full-architecture.svg' | relative_url }})

**Rule #1 of backend engineering:** Do **not** add Redis, Celery, AND RabbitMQ on Day 1 of a small project! Start with **FastAPI + PostgreSQL**, and introduce each tool only when you hit its specific problem.

---

## Complete Comparison Matrix

| Tool | Real Problem It Solves | Survives Restart? | Auto-Retry? | Extra Infra | Best Real-World Example |
|:-----|:-----------------------|:------------------|:------------|:------------|:------------------------|
| **FastAPI `BackgroundTasks`** | Fast response while doing tiny follow-up work | ❌ No | ❌ No | None | Audit log line, tiny notification |
| **Redis Cache** | Slow, repeated read queries hammering Postgres | Optional (in-memory) | — | Redis | Job board list, product catalog, dashboard stats |
| **Redis Rate Limiter** | Brute-force logins & abusive API bursts | Optional | — | Redis | `/auth/login` (`3/30s`), Free vs Pro API quotas |
| **Celery (+ Redis)** | Heavy Python jobs needing progress & retries | ✅ Yes | ✅ Yes | Redis + Worker | CSV/PDF export, bulk emails, image resizing |
| **RabbitMQ (`pika`)** | Reliable cross-language events + strict ACK/DLQ | ✅ Yes (durable) | ✅ Yes (DLQ) | RabbitMQ + Consumer | Order event → Billing (Go) + Email (Node) + Inventory (Python) |
| **Celery Beat** | Recurring scheduled maintenance / digests | ✅ Yes | ✅ Yes | Redis + Worker + 1 Beat | Nightly expired-token cleanup, 8 AM daily job digest |

---

## Scenario Quiz (Test Your Understanding!)

1. *"Users click **Export CSV**, and it takes 12 seconds to build 50,000 rows."*
   → **Celery + Redis** (return `202` + `task_id`, update `PROGRESS`, poll result).
2. *"Your homepage runs the same 4-table `JOIN` 1,000 times/minute, and jobs only change every few minutes."*
   → **Redis Cache-Aside** with TTL + invalidate on job `POST`/`PATCH`/`DELETE`.
3. *"Attackers are guessing passwords on `POST /auth/login` at 100 requests/second."*
   → **Redis Atomic Rate Limiter** returning `429 Too Many Requests` + `Retry-After`.
4. *"An Order API in FastAPI needs to notify a Node.js Email Service and a Go Shipping Service reliably even if one service is temporarily down."*
   → **RabbitMQ** durable queues with manual `basic_ack` and a **Dead Letter Queue (DLQ)**.
5. *"Clean up expired sessions every night at 2:00 AM UTC."*
   → **Celery Beat** (single scheduler container!) running an **idempotent** task.
6. *"Log one line to an audit file after signup in a small MVP."*
   → **FastAPI `BackgroundTasks`**.
