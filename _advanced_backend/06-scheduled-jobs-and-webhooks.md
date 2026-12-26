---
layout: page
title: Scheduled Jobs & Webhooks
permalink: /advanced-backend/scheduled-jobs/
nav_order: 7
---

# Demo 6: Celery Beat Cron Jobs & HMAC-Signed Webhooks

![Celery Beat scheduled jobs and HMAC-signed webhook delivery diagram with LPM watermark]({{ '/assets/images/adv-celery-beat-webhooks.svg' | relative_url }})

## When to Use vs When NOT to Use

| ✅ Good Fit | ❌ Bad Fit |
|:-----------|:----------|
| Nightly cleanup, daily digest emails, hourly syncing | Running **2 Beat containers** (triggers duplicate jobs!) |
| Delivering outbound **webhooks** with HMAC signature + retries | Non-idempotent tasks (always make them safe to re-run!) |

---

## 1. Start Redis with Docker

```bash
docker run -d --name lpm-redis -p 6379:6379 redis:7-alpine
```

## 2. Setup Standalone Folder

```powershell
mkdir demo-06-celery-beat
cd demo-06-celery-beat
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install "fastapi[standard]" "celery[redis]" httpx
```

## 3. Create `tasks.py` (Beat Schedule + HMAC Webhook Task)

```python
import hashlib
import hmac
import json
from datetime import datetime, timezone
import httpx
from celery import Celery
from celery.schedules import crontab

WEBHOOK_SECRET = "super-shared-webhook-secret"

celery_app = Celery("lpm_scheduler", broker="redis://127.0.0.1:6379/0")

celery_app.conf.beat_schedule = {
    # Demo: runs every 20 seconds so you can watch it live
    "cleanup-expired-tokens": {
        "task": "tasks.cleanup_expired_tokens",
        "schedule": 20.0,
    },
    # Production example: every day at 08:00 UTC
    "daily-job-digest": {
        "task": "tasks.send_daily_digest",
        "schedule": crontab(hour=8, minute=0),
    },
}
celery_app.conf.timezone = "UTC"


def sign_payload(body: bytes) -> str:
    digest = hmac.new(WEBHOOK_SECRET.encode(), body, hashlib.sha256).hexdigest()
    return f"sha256={digest}"


@celery_app.task
def cleanup_expired_tokens() -> str:
    now = datetime.now(timezone.utc).strftime("%H:%M:%S")
    msg = f"[{now} UTC] Cleanup ran idempotently — 0 duplicate side effects."
    print(msg)
    return msg


@celery_app.task
def send_daily_digest() -> str:
    now = datetime.now(timezone.utc).isoformat()
    msg = f"[{now}] Sent daily digest summary to subscribed candidates."
    print(msg)
    return msg


@celery_app.task(
    bind=True,
    autoretry_for=(httpx.HTTPError,),
    retry_backoff=3,
    max_retries=3,
)
def deliver_webhook(self, target_url: str, event: dict) -> int:
    body = json.dumps(event).encode("utf-8")
    headers = {
        "Content-Type": "application/json",
        "X-Webhook-Signature": sign_payload(body),
    }
    res = httpx.post(target_url, content=body, headers=headers, timeout=5.0)
    res.raise_for_status()
    print(f"[WEBHOOK] Delivered to {target_url} -> HTTP {res.status_code}")
    return res.status_code
```

## 4. Create `main.py` (Local Webhook Receiver + Trigger API)

```python
import hashlib
import hmac
from fastapi import FastAPI, Header, HTTPException, Request, status
from pydantic import BaseModel, HttpUrl

from tasks import WEBHOOK_SECRET, deliver_webhook

app = FastAPI(title="Demo 6 - Scheduled Jobs & Signed Webhooks")


class TriggerIn(BaseModel):
    event_type: str = "application.shortlisted"
    application_id: int = 42
    target_url: HttpUrl = "http://127.0.0.1:8000/webhook-receiver"


@app.post("/trigger-webhook", status_code=status.HTTP_202_ACCEPTED)
def trigger_webhook(payload: TriggerIn):
    event = {"type": payload.event_type, "application_id": payload.application_id}
    task = deliver_webhook.delay(str(payload.target_url), event)
    return {"task_id": task.id, "status": "queued"}


@app.post("/webhook-receiver")
async def receive_webhook(request: Request, x_webhook_signature: str = Header(default="")):
    raw_body = await request.body()
    expected = "sha256=" + hmac.new(WEBHOOK_SECRET.encode(), raw_body, hashlib.sha256).hexdigest()

    # Constant-time comparison prevents timing attacks!
    if not hmac.compare_digest(expected, x_webhook_signature):
        raise HTTPException(status_code=401, detail="Invalid webhook signature")

    print(f"[RECEIVER] Verified authentic webhook: {raw_body.decode()}")
    return {"verified": True}
```

## 5. Run All 3 Processes (3 Terminals)

```powershell
# Terminal 1 — Celery Worker (include --pool=solo on Windows)
celery -A tasks.celery_app worker --loglevel=info --pool=solo

# Terminal 2 — Celery Beat Scheduler (run ONLY ONE instance!)
celery -A tasks.celery_app beat --loglevel=info

# Terminal 3 — FastAPI Trigger + Receiver
fastapi dev main.py
```

## 6. Test

```bash
# Watch cleanup_expired_tokens fire automatically every 20s in Terminal 1!

# Trigger an HMAC-signed webhook delivery (Worker -> Receiver)
curl -X POST http://127.0.0.1:8000/trigger-webhook \
  -H "Content-Type: application/json" -d '{}'

# Spoofed unsigned request -> blocked with 401!
curl -i -X POST http://127.0.0.1:8000/webhook-receiver \
  -H "Content-Type: application/json" -d '{"fake":true}'
```

## Cleanup

```bash
docker rm -f lpm-redis
```
