---
layout: page
title: "Patterns: Repository, Service, DI"
permalink: /advanced-backend/design-patterns-architecture/
nav_order: 9
---

# Demo 8: Architecture Patterns (Repository, Service Layer & DI)

![Backend design patterns comparison diagram showing tangled route vs clean layered Router, Service, Repository, and Adapter architecture with LPM watermark]({{ '/assets/images/adv-design-patterns.svg' | relative_url }})

## Plain-English Guide (Read This First!)

Think of a restaurant — one chef doesn't greet guests, take orders, wash dishes, cook, and run the cash register at the same time. Good backend code separates jobs the exact same way:

| Pattern | Restaurant Analogy | What It Means in Code | Why It Matters |
|:--------|:-------------------|:----------------------|:---------------|
| **Repository** | **Pantry / Storekeeper** (only fetches & stores ingredients) | One class handles DB queries (`get`, `save`, `delete`) | Swap PostgreSQL ↔ fake memory repo in tests without touching business logic |
| **Service Layer** | **Head Chef** (follows recipes & rules, never serves tables) | Pure Python class enforcing rules (*"reject if out of stock"*) | Test rules without HTTP server; reuse the exact same logic in Celery workers! |
| **Dependency Injection (`Depends`)** | **Kitchen Manager** hands the chef the tools they need | Pass `repo` into `OrderService(repo)` instead of creating it inside | Easy to mock in `pytest`; zero hidden global state |

> **When NOT to over-engineer:** For a tiny 2-endpoint prototype or weekend script, putting simple code directly in a route is totally fine! Add Service + Repository layers once your app grows beyond a few endpoints, has real business rules, or needs proper unit tests.

---

## ❌ Bad Code: Fat Route Handler (Everything Tangled Together)

Why this breaks in real teams:
* You cannot unit-test the business rule (*"reject order if stock < qty"*) without starting HTTP + PostgreSQL!
* Changing the database or reusing order logic in a Celery worker forces copy-pasting code.

```python
# BAD: HTTP + business rules + DB dict/SQL all welded into one function
@app.post("/orders")
def create_order_bad(product_id: int, qty: int):
    prod = DB.get(product_id)  # Hardcoded global DB!
    if not prod:
        raise HTTPException(404, "Missing")
    if prod["stock"] < qty:
        raise HTTPException(400, "Out of stock")
    prod["stock"] -= qty
    total = prod["price"] * qty
    order = {"product_id": product_id, "qty": qty, "total": total}
    ORDERS.append(order)
    return order
```

---

## ✅ Fixed Better Code: Standalone Demo (`demo-08-repo-service/`)

Cleanly separates **Repository** (data access), **Service** (business rules), and **Router** (HTTP only), wired together via **Dependency Injection (`Depends`)**.

```powershell
mkdir demo-08-repo-service
cd demo-08-repo-service
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install "fastapi[standard]"
```

`main.py`:

```python
from typing import Annotated, Protocol
from fastapi import Depends, FastAPI, HTTPException
from pydantic import BaseModel, Field


# ---------- Domain Errors (framework-agnostic!) ----------
class NotFoundError(Exception):
    pass


class OutOfStockError(Exception):
    pass


# ---------- 1. Repository Interface + Implementation ----------
class ProductRepository(Protocol):
    def get(self, product_id: int) -> dict | None: ...
    def save(self, product: dict) -> dict: ...


class InMemoryProductRepo:
    """In production, swap this class for PostgresProductRepo(session)!"""

    def __init__(self, seed: dict[int, dict]):
        self._data = seed

    def get(self, product_id: int) -> dict | None:
        return self._data.get(product_id)

    def save(self, product: dict) -> dict:
        self._data[product["id"]] = product
        return product


# ---------- 2. Service Layer (pure business rules!) ----------
class OrderService:
    def __init__(self, products: ProductRepository):
        self.products = products
        self.orders: list[dict] = []

    def place_order(self, product_id: int, qty: int) -> dict:
        product = self.products.get(product_id)
        if not product:
            raise NotFoundError(f"Product {product_id} not found")
        if product["stock"] < qty:
            raise OutOfStockError(f"Only {product['stock']} left in stock")

        product["stock"] -= qty
        self.products.save(product)

        order = {
            "order_id": len(self.orders) + 1,
            "product": product["name"],
            "qty": qty,
            "total": product["price"] * qty,
        }
        self.orders.append(order)
        return order


# ---------- 3. Dependency Injection wiring ----------
_repo = InMemoryProductRepo(
    {
        1: {"id": 1, "name": "Mechanical Keyboard", "price": 2499, "stock": 5},
        2: {"id": 2, "name": "Wireless Mouse", "price": 799, "stock": 2},
    }
)
_service = OrderService(_repo)


def get_order_service() -> OrderService:
    return _service


# ---------- 4. Thin HTTP Router ----------
class OrderIn(BaseModel):
    product_id: int
    qty: int = Field(gt=0)


app = FastAPI(title="Demo 8 - Repository + Service + DI")


@app.post("/orders", status_code=201)
def create_order(
    payload: OrderIn,
    service: Annotated[OrderService, Depends(get_order_service)],
):
    try:
        return service.place_order(payload.product_id, payload.qty)
    except NotFoundError as exc:
        raise HTTPException(status_code=404, detail=str(exc))
    except OutOfStockError as exc:
        raise HTTPException(status_code=409, detail=str(exc))
```

## Run & Test

```bash
fastapi dev main.py
```

```bash
# Valid order (201, stock drops 2 -> 0)
curl -X POST http://127.0.0.1:8000/orders \
  -H "Content-Type: application/json" -d '{"product_id": 2, "qty": 2}'

# Exceeds stock -> 409 Conflict
curl -i -X POST http://127.0.0.1:8000/orders \
  -H "Content-Type: application/json" -d '{"product_id": 2, "qty": 1}'

# Unit-test OrderService directly with ZERO HTTP server!
python -c "from main import InMemoryProductRepo, OrderService; s = OrderService(InMemoryProductRepo({1:{'id':1,'name':'Pen','price':10,'stock':3}})); print(s.place_order(1, 2))"
```
