---
layout: page
title: FastAPI BackgroundTasks
permalink: /advanced-backend/fastapi-background-tasks/
nav_order: 2
---

# Demo 1: FastAPI `BackgroundTasks` (In-Process)

![FastAPI BackgroundTasks architecture diagram with LPM watermark]({{ '/assets/images/adv-bg-tasks.svg' | relative_url }})

## When to Use vs When NOT to Use

| ✅ Good Fit | ❌ Bad Fit (Use Celery / RabbitMQ Instead) |
|:-----------|:------------------------------------------|
| Quick audit log line | Payment processing or invoicing |
| Non-critical welcome email ping | Heavy PDF/video generation (blocks worker thread!) |
| Small analytics counter update | Anything requiring **retries** or **status tracking** |

---

## Standalone Project (`demo-01-bg-tasks/`)

```powershell
mkdir demo-01-bg-tasks
cd demo-01-bg-tasks
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install "fastapi[standard]"
```

*(Linux/macOS: `source .venv/bin/activate`)*

## `main.py`

Includes duplicate-email protection (`409`), safe error logging inside background jobs, structured JSONL audit logging, and live `/stats` inspection:

```python
import json
import logging
import time
from datetime import datetime, timezone
from fastapi import BackgroundTasks, FastAPI, HTTPException, status
from pydantic import BaseModel, EmailStr, Field

logging.basicConfig(level=logging.INFO, format="%(asctime)s | %(levelname)s | %(message)s")
logger = logging.getLogger("demo01")

app = FastAPI(title="Demo 1 - BackgroundTasks Signup Service")

users_db: dict[str, dict] = {}
stats = {"signups": 0, "emails_sent": 0, "audit_events": 0}


class SignupIn(BaseModel):
    full_name: str = Field(min_length=2, max_length=100)
    email: EmailStr


def send_welcome_email(email: str, full_name: str) -> None:
    try:
        logger.info("[BG START] Sending welcome email to %s", email)
        time.sleep(3)  # Simulate SMTP network latency
        stats["emails_sent"] += 1
        logger.info("[BG DONE]  Email delivered to %s <%s>", full_name, email)
    except Exception:
        logger.exception("Failed to send welcome email to %s", email)


def write_audit_log(event: str, email: str) -> None:
    entry = {
        "timestamp": datetime.now(timezone.utc).isoformat(),
        "event": event,
        "email": email,
    }
    with open("audit.jsonl", "a", encoding="utf-8") as f:
        f.write(json.dumps(entry) + "\n")
    stats["audit_events"] += 1
    logger.info("[BG AUDIT] Logged %s for %s", event, email)


def notify_analytics(email: str) -> None:
    time.sleep(0.5)
    logger.info("[BG METRIC] Recorded signup funnel event for %s", email)


@app.post("/signup", status_code=status.HTTP_202_ACCEPTED)
def signup(payload: SignupIn, background_tasks: BackgroundTasks):
    email = payload.email.lower()
    if email in users_db:
        raise HTTPException(status_code=409, detail="Email already registered")

    user = {"full_name": payload.full_name.strip(), "email": email}
    users_db[email] = user
    stats["signups"] += 1

    # All 3 run sequentially in-process AFTER HTTP 202 is sent!
    background_tasks.add_task(send_welcome_email, email, user["full_name"])
    background_tasks.add_task(write_audit_log, "USER_SIGNUP", email)
    background_tasks.add_task(notify_analytics, email)

    return {"message": "Account created. Follow-up tasks queued.", "user": user}


@app.get("/stats")
def get_stats():
    return stats
```

## Run & Test

```bash
fastapi dev main.py
```

```bash
# 1. Signup returns 202 immediately (~10ms), NOT after 3.5s!
curl -w "\nTime: %{time_total}s\n" -X POST http://127.0.0.1:8000/signup \
  -H "Content-Type: application/json" \
  -d '{"full_name":"Anu Menon","email":"anu@example.com"}'

# 2. Check /stats right away (emails_sent = 0), then again after 4s (emails_sent = 1!)
curl http://127.0.0.1:8000/stats

# 3. Duplicate email -> 409 Conflict
curl -i -X POST http://127.0.0.1:8000/signup \
  -H "Content-Type: application/json" \
  -d '{"full_name":"Anu Menon","email":"anu@example.com"}'
```

Inspect `audit.jsonl` created in the same folder!
