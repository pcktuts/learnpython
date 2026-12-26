---
layout: page
title: Modular Monolith vs Microservices
permalink: /advanced-backend/monolith-vs-microservices/
nav_order: 12
---

# Modular Monolith vs Microservices

![Architecture evolution from tangled monolith to modular monolith to microservices with LPM watermark]({{ '/assets/images/sys-monolith-vs-microservices.svg' | relative_url }})

Every junior developer hears *"we should use microservices!"* — in reality, **most startups and small teams should START with a Modular Monolith** and split out microservices *only* when a real problem forces it.

## Plain-English Comparison

| Aspect | Tangled Monolith | **Modular Monolith** ★ | Microservices |
|:-------|:-----------------|:-----------------------|:--------------|
| **Deployment** | 1 app | **1 app** (simple!) | 5–50 separate services |
| **Database** | 1 shared DB (messy) | **1 Postgres DB** (clean module ownership + ACID!) | **1 DB per service** (no cross-DB JOINs!) |
| **Code boundaries** | None (spaghetti!) | **Strict modules** (`auth/`, `jobs/`, `applications/`) | Network boundary (HTTP / RabbitMQ) |
| **Debugging** | Hard | **Easy** (1 log stream, normal stack traces) | Hard (distributed tracing needed) |
| **Scaling** | Whole app together | Whole app together (usually plenty up to 100k+ users!) | Scale **only** hot services (e.g., Search) |
| **Best Team Size** | Avoid | **1–15 developers** | **20+ developers / multiple squads** |

## What a Modular Monolith Looks Like in FastAPI

```text
app/
├── modules/
│   ├── auth/          # router.py, service.py, repository.py, schemas.py
│   ├── jobs/          # router.py, service.py, repository.py, schemas.py
│   └── applications/  # router.py, service.py, repository.py, schemas.py
└── main.py            # Mounts all 3 routers into ONE FastAPI app!
```

**Golden rule inside a Modular Monolith:** `applications` calls `jobs.service.get_open_job(job_id)` — it does **NOT** reach directly into `jobs`'s internal repository or mutate `jobs`'s tables secretly! That way, if `jobs` ever grows huge in Year 3, extracting it into its own microservice takes days instead of a painful rewrite.

## When to Finally Extract a Microservice
* One specific workload has **radically different scaling or hardware** (e.g., AI/video worker needing GPUs).
* Two separate teams step on each other's deployments daily.
* Different parts genuinely need **different languages** (e.g., FastAPI + Go high-throughput service).
