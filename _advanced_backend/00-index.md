---
layout: page
title: Overview
permalink: /advanced-backend/
nav_order: 1
---

# Advanced Backend Engineering

Real production backends don't make users wait 10 seconds for a welcome email, PDF report, or slow database query. This section teaches **production async, queueing, caching, and rate-limiting patterns** — and **every single lesson is a standalone, independently executable mini-project**.

## Standalone Hands-On Demos

| Demo | Topic | External Service | What You Build |
|:-----|:------|:-----------------|:---------------|
| **1** | [FastAPI BackgroundTasks]({{ '/advanced-backend/fastapi-background-tasks/' | relative_url }}) | None | Instant `202` signup + background email & audit log |
| **2** | [Caching with Redis]({{ '/advanced-backend/redis-caching/' | relative_url }}) | Redis (`docker run`) | Cache-aside API with TTL, `X-Cache: HIT/MISS` & invalidation |
| **3** | [Celery + Redis Workers]({{ '/advanced-backend/celery-async-jobs/' | relative_url }}) | Redis (`docker run`) | Offloaded report job, status polling & auto-retries |
| **4** | [RabbitMQ Message Queue]({{ '/advanced-backend/rabbitmq-message-queue/' | relative_url }}) | RabbitMQ (`docker run`) | Durable producer/consumer with manual `ack` & Management UI |
| **5** | [Rate Limiting (Redis)]({{ '/advanced-backend/rate-limiting/' | relative_url }}) | Redis (`docker run`) | Atomic fixed-window limiter returning `429 Too Many Requests` |
| **6** | [Scheduled Jobs & Webhooks]({{ '/advanced-backend/scheduled-jobs/' | relative_url }}) | Redis (`docker run`) | Celery Beat cron jobs + HMAC-signed webhook delivery |
| **7** | [API Versioning]({{ '/advanced-backend/api-versioning/' | relative_url }}) | None | Bad vs Fixed `/api/v1` + `/api/v2`, shared service & `Sunset` headers |
| **8** | [Patterns: Repository, Service, DI]({{ '/advanced-backend/design-patterns-architecture/' | relative_url }}) | None | Bad fat route vs clean layered architecture |
| **9** | [Patterns: Strategy, Factory, Adapter]({{ '/advanced-backend/design-patterns-behavioral/' | relative_url }}) | None | Bad `if/elif` & vendor lock-in vs clean pluggable checkout |
| **10** | [SOLID Principles]({{ '/advanced-backend/solid-principles/' | relative_url }}) | None | All 5 principles (S, O, L, I, D) — Bad vs Fixed + runnable script |
| **11** | [Modular Monolith vs Microservices]({{ '/advanced-backend/monolith-vs-microservices/' | relative_url }}) | — | Architecture evolution diagram & when to split services |
| **12** | [API Gateway]({{ '/advanced-backend/api-gateway/' | relative_url }}) | — | Single smart front door vs reverse proxy diagram |
| **13** | [Distributed Systems Intro]({{ '/advanced-backend/distributed-systems/' | relative_url }}) | — | CAP Theorem, timeouts, idempotency, circuit breaker & consistency |
| **14** | [Vertical vs Horizontal Scaling]({{ '/advanced-backend/scaling/' | relative_url }}) | — | Scale Up vs Scale Out, stateless apps, load balancers & read replicas |
| **15** | [Big O Notation & Performance]({{ '/advanced-backend/big-o-notation/' | relative_url }}) | None | Growth curves, `O(n)` vs `O(log n)` vs `O(1)`, N+1 fixes & Python benchmark |
| **16** | [Async, Multithreading & the GIL]({{ '/advanced-backend/concurrency-parallelism-gil/' | relative_url }}) | None | Sync vs concurrency vs parallelism, `Lock`, GIL explained & runnable benchmark |
| **Guide** | [When to Use What?]({{ '/advanced-backend/when-to-use-what/' | relative_url }}) | — | Complete architecture diagram, decision matrix & quiz |

## Prerequisites
* **Python 3.12+** & basic FastAPI knowledge from [FastAPI]({{ '/fastapi/' | relative_url }}).
* **Docker Desktop** (for running Redis & RabbitMQ cleanly in one command — no messy Windows installs!).
