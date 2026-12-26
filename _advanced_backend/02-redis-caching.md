---
layout: page
title: Caching with Redis
permalink: /advanced-backend/redis-caching/
nav_order: 3
---

# Demo 2: Full Redis Catalog Cache (TTL, Invalidation & Metrics)

![Redis Cache-Aside pattern and invalidation diagram with LPM watermark]({{ '/assets/images/adv-redis-caching.svg' | relative_url }})

## When to Use vs When NOT to Use

| ✅ Good Fit | ❌ Bad Fit |
|:-----------|:----------|
| Read-heavy product catalogs, job boards, public stats | Frequently changing bank balances / stock counts |
| Expensive `GROUP BY` / multi-join dashboard queries | Storing data permanently without PostgreSQL backup |
| Reducing database CPU load during traffic spikes | Caching sensitive user data under shared keys! |

---

## 1. Start Redis with Docker

```bash
docker run -d --name lpm-redis -p 6379:6379 redis:7-alpine
```

## 2. Setup Standalone Folder

```powershell
mkdir demo-02-redis-cache
cd demo-02-redis-cache
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install "fastapi[standard]" redis
```

## 3. Create `main.py`

Full catalog CRUD with **both item cache (`product:{id}`) and list cache (`products:list`)**, `X-Cache` & `X-Response-Time-Ms` headers, proper invalidation on `POST`/`PATCH`/`DELETE`, and `/cache/stats` hit-rate reporting:

```python
import json
import time
import redis
from fastapi import FastAPI, HTTPException, Response, status
from pydantic import BaseModel, Field

app = FastAPI(title="Demo 2 - Redis Cache-Aside Catalog")
cache = redis.Redis(host="127.0.0.1", port=6379, decode_responses=True)

TTL_SECONDS = 60
LIST_KEY = "products:list"

# Simulated slow SQL database
PRODUCTS_DB: dict[int, dict] = {
    1: {"id": 1, "name": "Wireless Mouse", "price": 799, "stock": 25},
    2: {"id": 2, "name": "Mechanical Keyboard", "price": 2499, "stock": 10},
    3: {"id": 3, "name": "USB-C Hub", "price": 1299, "stock": 18},
}
next_id = 4
metrics = {"hits": 0, "misses": 0}


class ProductCreate(BaseModel):
    name: str = Field(min_length=2)
    price: int = Field(gt=0)
    stock: int = Field(ge=0)


class ProductUpdate(BaseModel):
    price: int | None = Field(default=None, gt=0)
    stock: int | None = Field(default=None, ge=0)


def invalidate_product_cache(product_id: int | None = None) -> None:
    keys = [LIST_KEY]
    if product_id is not None:
        keys.append(f"product:{product_id}")
    cache.delete(*keys)


@app.get("/products")
def list_products(response: Response):
    start = time.perf_counter()
    cached = cache.get(LIST_KEY)
    if cached:
        metrics["hits"] += 1
        response.headers["X-Cache"] = "HIT"
        response.headers["X-Response-Time-Ms"] = f"{(time.perf_counter() - start) * 1000:.2f}"
        return json.loads(cached)

    metrics["misses"] += 1
    time.sleep(1.2)  # Simulate heavy SQL query
    items = list(PRODUCTS_DB.values())
    cache.setex(LIST_KEY, TTL_SECONDS, json.dumps(items))
    response.headers["X-Cache"] = "MISS"
    response.headers["X-Response-Time-Ms"] = f"{(time.perf_counter() - start) * 1000:.2f}"
    return items


@app.get("/products/{product_id}")
def get_product(product_id: int, response: Response):
    start = time.perf_counter()
    key = f"product:{product_id}"
    cached = cache.get(key)
    if cached:
        metrics["hits"] += 1
        response.headers["X-Cache"] = "HIT"
        response.headers["X-Response-Time-Ms"] = f"{(time.perf_counter() - start) * 1000:.2f}"
        return json.loads(cached)

    metrics["misses"] += 1
    time.sleep(1.2)
    product = PRODUCTS_DB.get(product_id)
    if not product:
        raise HTTPException(status_code=404, detail="Product not found")

    cache.setex(key, TTL_SECONDS, json.dumps(product))
    response.headers["X-Cache"] = "MISS"
    response.headers["X-Response-Time-Ms"] = f"{(time.perf_counter() - start) * 1000:.2f}"
    return product


@app.post("/products", status_code=status.HTTP_201_CREATED)
def create_product(payload: ProductCreate):
    global next_id
    item = {"id": next_id, **payload.model_dump()}
    PRODUCTS_DB[next_id] = item
    next_id += 1
    invalidate_product_cache()
    return item


@app.patch("/products/{product_id}")
def update_product(product_id: int, payload: ProductUpdate):
    product = PRODUCTS_DB.get(product_id)
    if not product:
        raise HTTPException(status_code=404, detail="Product not found")
    product.update(payload.model_dump(exclude_unset=True))
    invalidate_product_cache(product_id)  # Bust BOTH item & list cache!
    return product


@app.delete("/products/{product_id}", status_code=status.HTTP_204_NO_CONTENT)
def delete_product(product_id: int):
    if product_id not in PRODUCTS_DB:
        raise HTTPException(status_code=404, detail="Product not found")
    del PRODUCTS_DB[product_id]
    invalidate_product_cache(product_id)
    return Response(status_code=status.HTTP_204_NO_CONTENT)


@app.get("/cache/stats")
def cache_stats():
    total = metrics["hits"] + metrics["misses"]
    hit_rate = round((metrics["hits"] / total) * 100, 1) if total else 0.0
    keys = {k: cache.ttl(k) for k in cache.keys("product*")}
    return {"hits": metrics["hits"], "misses": metrics["misses"], "hit_rate_pct": hit_rate, "keys_ttl_s": keys}
```

## 4. Run & Test

```bash
fastapi dev main.py
```

```bash
# MISS (~1200ms) -> HIT (~2ms)
curl -i http://127.0.0.1:8000/products
curl -i http://127.0.0.1:8000/products

# Inspect hit rate & remaining TTL seconds
curl http://127.0.0.1:8000/cache/stats

# Update invalidates BOTH product:1 AND products:list!
curl -X PATCH http://127.0.0.1:8000/products/1 \
  -H "Content-Type: application/json" -d '{"price": 649}'

# Next GET fetches fresh data (X-Cache: MISS)
curl -i http://127.0.0.1:8000/products/1
```

## Cleanup

```bash
docker rm -f lpm-redis
```
