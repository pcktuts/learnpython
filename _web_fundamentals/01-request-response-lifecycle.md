---
layout: page
title: Request–Response Lifecycle
permalink: /web-fundamentals/request-response-lifecycle/
nav_order: 2
---

# The HTTP Request–Response Lifecycle

What actually happens in the ~150 milliseconds between typing **`https://hiretrack.app/jobs`** and seeing job cards appear on your screen?

![HTTP Request–Response Lifecycle diagram with LPM watermark]({{ '/assets/images/web-request-response-lifecycle.svg' | relative_url }})

---

## Anatomy of an HTTP Request

```text
GET /jobs?search=python&page=1 HTTP/1.1
Host: api.hiretrack.app
Authorization: Bearer eyJhbGciOiJIUzI1NiIs...
Accept: application/json
```

* **Method (`GET`):** What action the client wants.
* **Path + Query (`?search=python`):** Which resource & filters.
* **Headers:** Extra metadata (`Authorization`, `Content-Type`, `Accept`).
* **Body (optional):** JSON payload sent in `POST`/`PATCH` requests.

## Anatomy of an HTTP Response

```text
HTTP/1.1 200 OK
Content-Type: application/json
Cache-Control: no-store

{"items": [{"id": 1, "title": "Python Developer"}], "total": 1}
```

## HTTP Is **Stateless**

The server **does not remember** your previous request automatically. That's why clients resend proof of identity (like `Authorization: Bearer <JWT>` or a secure session cookie) on every protected request!

## Try Inspecting a Real Request Yourself
1. Open Chrome/Edge/Firefox → press **`F12`** → **Network** tab.
2. Refresh any webpage or call your local FastAPI app (`http://127.0.0.1:8000/tasks`).
3. Click a request to inspect **Headers**, **Payload**, **Status**, **Response**, and **Timing**.

Or from your terminal:

```bash
curl -v http://127.0.0.1:8000/health
```
