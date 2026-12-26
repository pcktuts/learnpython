---
layout: page
title: Rate Limiting (Redis)
permalink: /advanced-backend/rate-limiting/
nav_order: 6
---

# Demo 5: Tiered & Per-IP Rate Limiting with Redis

![Redis atomic tiered rate limiting architecture diagram with LPM watermark]({{ '/assets/images/adv-rate-limiting.svg' | relative_url }})

## When to Use vs When NOT to Use

| ✅ Good Fit | ❌ Bad Fit |
|:-----------|:----------|
| Stopping brute-force attacks on `/auth/login` | Replacing real authentication / authorization |
| Free vs Pro API quotas across **multiple** FastAPI instances | Storing limits in a Python `dict` (breaks when you scale!) |
| Protecting expensive search/export endpoints from abuse | Relying solely on client IP behind shared office Wi-Fi without user/key limits |

---

## 1. Start Redis with Docker

```bash
docker run -d --name lpm-redis -p 6379:6379 redis:7-alpine
```

## 2. Setup Standalone Folder

```powershell
mkdir demo-05-rate-limiting
cd demo-05-rate-limiting
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install "fastapi[standard]" redis
```

## 3. Create `main.py`

Implements **both**:
1. **Per-IP brute-force protection** on `POST /auth/login` (`3 req / 30s`)
2. **Tiered API key quotas** on `GET /api/data` (`free-key`: `4 / 30s`, `pro-key`: `15 / 30s`)
3. Standard headers: **`X-RateLimit-Limit`**, **`X-RateLimit-Remaining`**, **`X-RateLimit-Reset`**, and **`Retry-After`**

```python
import redis
from fastapi import Depends, FastAPI, Header, HTTPException, Request, Response, status

app = FastAPI(title="Demo 5 - Tiered Redis Rate Limiter")
r = redis.Redis(host="127.0.0.1", port=6379, decode_responses=True)

API_KEY_TIERS = {
    "free-key": (4, 30),   # 4 requests per 30s
    "pro-key": (15, 30),   # 15 requests per 30s
}


def check_limit(key: str, limit: int, window_s: int, response: Response) -> None:
    pipe = r.pipeline()
    pipe.incr(key)
    pipe.ttl(key)
    count, ttl = pipe.execute()

    if count == 1 or ttl < 0:
        r.expire(key, window_s)
        ttl = window_s

    remaining = max(limit - count, 0)
    response.headers["X-RateLimit-Limit"] = str(limit)
    response.headers["X-RateLimit-Remaining"] = str(remaining)
    response.headers["X-RateLimit-Reset"] = str(ttl)

    if count > limit:
        raise HTTPException(
            status_code=status.HTTP_429_TOO_MANY_REQUESTS,
            detail=f"Rate limit exceeded ({limit}/{window_s}s). Retry in {ttl}s.",
            headers={
                "Retry-After": str(max(ttl, 1)),
                "X-RateLimit-Limit": str(limit),
                "X-RateLimit-Remaining": "0",
            },
        )


def ip_rate_limit(limit: int, window_s: int):
    def dep(request: Request, response: Response) -> None:
        ip = request.client.host if request.client else "unknown"
        check_limit(f"rl:ip:{request.url.path}:{ip}", limit, window_s, response)

    return dep


def tiered_key_limit(response: Response, x_api_key: str = Header(default="free-key")):
    tier = API_KEY_TIERS.get(x_api_key)
    if not tier:
        raise HTTPException(status_code=401, detail="Invalid API key")
    limit, window_s = tier
    check_limit(f"rl:key:{x_api_key}", limit, window_s, response)


@app.post("/auth/login", dependencies=[Depends(ip_rate_limit(limit=3, window_s=30))])
def login():
    return {"message": "Login attempt processed"}


@app.get("/api/data", dependencies=[Depends(tiered_key_limit)])
def get_data(x_api_key: str = Header(default="free-key")):
    return {"tier_key": x_api_key, "data": [1, 2, 3]}
```

## 4. Run & Test

```bash
fastapi dev main.py
```

**PowerShell:**
```powershell
# 1. Test per-IP login protection (calls 1-3 = 200, call 4 = 429!)
1..4 | ForEach-Object { curl.exe -s -o NUL -w "Login $_ -> HTTP %{http_code}`n" -X POST http://127.0.0.1:8000/auth/login }

# 2. Test free-key quota (4 allowed, 5th = 429) vs pro-key (still 200!)
1..5 | ForEach-Object { curl.exe -s -o NUL -w "Free $_ -> HTTP %{http_code}`n" -H "X-API-Key: free-key" http://127.0.0.1:8000/api/data }
curl.exe -i -H "X-API-Key: pro-key" http://127.0.0.1:8000/api/data
```

## Cleanup

```bash
docker rm -f lpm-redis
```
