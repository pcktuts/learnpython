---
layout: page
title: Distributed Systems Intro
permalink: /advanced-backend/distributed-systems/
nav_order: 14
---

# Distributed Systems Intro (CAP Theorem & Resilience)

![Distributed systems CAP theorem triangle and 4 survival patterns diagram with LPM watermark]({{ '/assets/images/sys-distributed-cap.svg' | relative_url }})

The moment your app spans **more than one machine** (FastAPI + PostgreSQL + Redis + Celery + Payment API), you have a **distributed system** — and **networks fail all the time**!

## The CAP Theorem (Plain English)

During a **network partition (`P`)** (two servers lose communication with each other), a distributed data store must choose **either**:

* **CP (Consistency + Partition Tolerance):** Refuse requests (return an error) rather than return **stale/wrong data**.
  * *Examples:* Banking ledgers, PostgreSQL clusters — *you must never show a wrong bank balance!*
* **AP (Availability + Partition Tolerance):** Always return a response even if it might be **slightly stale**.
  * *Examples:* DNS, social media feeds, shopping carts, read caches — *slightly stale is better than showing an error page!*

*(Note: **P** is not optional on real networks, because cables and routers always drop packets eventually!)*

---

## 4 Patterns That Keep Distributed Apps Alive

| Pattern | Real Problem It Solves | Practical Example |
|:--------|:-----------------------|:------------------|
| **1. Timeouts + Exponential Backoff** | One slow vendor hangs all your FastAPI workers | Set `timeout=5s`; retry after `1s → 2s → 4s` + random jitter |
| **2. Idempotency Keys** | Network timeout causes user/client to retry `POST /pay` | Pass `Idempotency-Key` header (`UNIQUE` in DB) so retries never charge twice |
| **3. Circuit Breaker** | Hammering a crashed service prevents it from ever recovering | After 5 failures, fail fast for 30s, then test 1 request to recover |
| **4. Eventual Consistency** | Keeping cache/search index/email synced across services | User updates profile → Postgres updates now → Redis/Elasticsearch catch up milliseconds later |

### Quick Interview Tip:
When asked *"How would you handle a flaky payment API?"*, mention **timeouts + idempotency key + retries with exponential backoff + circuit breaker** — interviewers immediately recognize production thinking!
