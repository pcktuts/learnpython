---
layout: page
title: Celery + Redis Workers
permalink: /advanced-backend/celery-async-jobs/
nav_order: 4
---

# Demo 3: Celery + Redis (Progress Tracking, Retries & Cancel)

![Celery + Redis distributed async job architecture diagram with LPM watermark]({{ '/assets/images/adv-celery-redis.svg' | relative_url }})

## When to Use vs When NOT to Use

| ✅ Good Fit | ❌ Bad Fit |
|:-----------|:----------|
| Heavy Python jobs (CSV/PDF exports, image/video processing) | Simple <200ms tasks where `BackgroundTasks` is enough |
| Jobs needing **progress bars (`0% → 100%`)** & polling | Cross-language event pipelines (prefer **RabbitMQ**) |
| Jobs needing **exponential-backoff retries** & cancellation | High-frequency stream analytics (prefer Kafka) |

---

## 1. Start Redis with Docker

```bash
docker run -d --name lpm-redis -p 6379:6379 redis:7-alpine
```

## 2. Setup Standalone Folder

```powershell
mkdir demo-03-celery
cd demo-03-celery
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install "fastapi[standard]" "celery[redis]"
```

## 3. Create `tasks.py`

A realistic **CSV Export Worker** that streams rows in chunks, reports live **`PROGRESS`** percentages, writes the real `.csv` file into `exports/`, and **auto-retries** with exponential backoff on transient failures:

```python
import csv
import os
import random
import time
from celery import Celery

celery_app = Celery(
    "lpm_export_worker",
    broker="redis://127.0.0.1:6379/0",
    backend="redis://127.0.0.1:6379/1",
)
celery_app.conf.task_track_started = True


@celery_app.task(
    bind=True,
    autoretry_for=(RuntimeError,),
    retry_backoff=2,       # 2s -> 4s -> 8s
    retry_jitter=True,
    max_retries=3,
)
def generate_csv_export(self, month: str, row_count: int = 500) -> dict:
    # Simulate flaky upstream DB replica on first attempt occasionally
    if self.request.retries == 0 and random.random() < 0.25:
        raise RuntimeError("Transient DB connection error — retrying!")

    os.makedirs("exports", exist_ok=True)
    file_path = os.path.join("exports", f"sales_{month}_{self.request.id[:8]}.csv")

    steps = 5
    rows_per_step = row_count // steps
    written = 0

    with open(file_path, "w", newline="", encoding="utf-8") as f:
        writer = csv.writer(f)
        writer.writerow(["order_id", "month", "amount_inr"])
        for step in range(1, steps + 1):
            time.sleep(1.5)  # Simulate heavy chunk query
            for j in range(rows_per_step):
                written += 1
                writer.writerow([written, month, random.randint(299, 4999)])

            self.update_state(
                state="PROGRESS",
                meta={"percent": int((step / steps) * 100), "rows_written": written},
            )

    return {"month": month, "rows_written": written, "file_path": file_path}
```

## 4. Create `main.py`

```python
from celery.result import AsyncResult
from fastapi import FastAPI, status
from pydantic import BaseModel, Field

from tasks import celery_app, generate_csv_export

app = FastAPI(title="Demo 3 - Celery Async CSV Exports")


class ExportRequest(BaseModel):
    month: str = Field(default="2026-12", pattern=r"^\d{4}-\d{2}$")
    row_count: int = Field(default=500, ge=50, le=5000)


@app.post("/exports", status_code=status.HTTP_202_ACCEPTED)
def start_export(payload: ExportRequest):
    task = generate_csv_export.delay(payload.month, payload.row_count)
    return {
        "task_id": task.id,
        "status": "queued",
        "poll_url": f"/exports/{task.id}",
    }


@app.get("/exports/{task_id}")
def get_export_status(task_id: str):
    res = AsyncResult(task_id, app=celery_app)
    body = {"task_id": task_id, "state": res.state}

    if res.state == "PROGRESS":
        body["progress"] = res.info
    elif res.successful():
        body["result"] = res.result
    elif res.failed():
        body["error"] = str(res.result)

    return body


@app.post("/exports/{task_id}/cancel")
def cancel_export(task_id: str):
    celery_app.control.revoke(task_id, terminate=True)
    return {"task_id": task_id, "status": "revoked"}
```

## 5. Run Both Processes (2 Terminals)

**Terminal 1 — Celery Worker:**
```powershell
# Windows requires --pool=solo
celery -A tasks.celery_app worker --loglevel=info --pool=solo
```
*(Linux/macOS: `celery -A tasks.celery_app worker --loglevel=info --concurrency=4`)*

**Terminal 2 — FastAPI:**
```bash
fastapi dev main.py
```

## 6. Test Progress, Result & Cancel

```bash
# 1. Start export (returns immediately!)
curl -X POST http://127.0.0.1:8000/exports \
  -H "Content-Type: application/json" \
  -d '{"month": "2026-12", "row_count": 500}'

# 2. Poll every 2 seconds: watch PENDING -> PROGRESS (20%, 40%, 60%...) -> SUCCESS!
curl http://127.0.0.1:8000/exports/PASTE_TASK_ID_HERE

# 3. Check the generated CSV file inside exports/
```

## Cleanup

```bash
docker rm -f lpm-redis
```
