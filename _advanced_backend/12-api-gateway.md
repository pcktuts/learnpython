---
layout: page
title: API Gateway
permalink: /advanced-backend/api-gateway/
nav_order: 13
---

# API Gateway (One Smart Front Door)

![API Gateway architecture diagram routing clients through a single secure entry point to internal microservices with LPM watermark]({{ '/assets/images/sys-api-gateway.svg' | relative_url }})

## The Problem Without an API Gateway

Imagine your **HireTrack** frontend calling 3 separate microservice addresses directly:
* `https://auth-svc-8001.hiretrack.app`
* `https://jobs-svc-8002.hiretrack.app`
* `https://apps-svc-8003.hiretrack.app`

Every single service would have to duplicate **CORS**, **SSL**, **JWT validation**, **rate limiting**, and **API versioning** — and every client breaks if an internal service moves!

## How an API Gateway Solves It

An **API Gateway** (examples: **Kong**, **AWS API Gateway**, **Traefik**, **Nginx**) sits in front of your microservices as **one public entry point** (`https://api.hiretrack.app`):

| Responsibility | What It Does |
|:---------------|:-------------|
| **Routing** | `/auth/*` → `:8001`, `/jobs/*` → `:8002`, `/apps/*` → `:8003` |
| **Authentication** | Verifies JWT once at the edge; forwards `X-User-Id` & `X-User-Role` internally |
| **Rate Limiting** | Stops abusive clients with `429` **before** traffic touches internal services |
| **SSL / TLS & CORS** | One place to manage HTTPS certificates and allowed origins |
| **Observability** | Attaches a unique `X-Request-ID` header for tracing across all services |

## Reverse Proxy vs API Gateway (Interview Classic!)
* **Reverse Proxy (Nginx):** Primarily forwards traffic, handles SSL, compression, and static files.
* **API Gateway:** *Is* a reverse proxy **plus API-aware features** (JWT verification, per-key quotas/rate limiting, request/response transformation, versioning, response aggregation).

> **When NOT to add a heavy API Gateway:** If you have **one** FastAPI Modular Monolith, plain **Nginx** (or Render/Railway's built-in proxy) is completely enough — FastAPI handles auth and routing cleanly!
