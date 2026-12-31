---
layout: page
title: "Patterns: Strategy, Factory, Adapter"
permalink: /advanced-backend/design-patterns-behavioral/
nav_order: 10
---

# Demo 9: Real-World Patterns (Strategy, Factory & Adapter)

These 3 patterns eliminate messy `if/elif/elif` chains and **third-party vendor lock-in** in real payment, discount, and notification systems.

![Diagram explaining Strategy, Factory, and Adapter design patterns with real-world analogies and payment gateway examples with LPM watermark]({{ '/assets/images/adv-patterns-behavioral.svg' | relative_url }})

*(Click the diagram to zoom full-screen.)*

## Plain-English Guide (Read This First!)

| Pattern | Real-Life Analogy | Problem It Solves | Why It Matters |
|:--------|:------------------|:------------------|:---------------|
| **Strategy** | Choosing Google Maps route (**Car / Bike / Walk**) — same destination, interchangeable calculation | Giant `if promo == ... elif ... elif ...` chains | Add a new discount/tax rule without risking edits to existing tested rules |
| **Factory** | **Order desk** that creates the right item when you ask for `"razorpay"` or `"stripe"` | Duplicated `if provider == ...` setup scattered across files | One single place decides which object to build |
| **Adapter** | **Travel power plug adapter** letting your Indian charger fit a UK wall socket | Incompatible 3rd-party SDK method names leaking into your app | Swap Razorpay ↔ Stripe or Twilio ↔ AWS SNS by changing **one** adapter class |

> **When NOT to over-engineer:** If you only have **1** payment provider forever and **1** discount formula, don't force 5 classes yet. Introduce these patterns the moment a **2nd or 3rd** option appears or vendor lock-in starts hurting!

---

## 1. Strategy Pattern (Pluggable Discount Rules)

### ❌ Bad Code
```python
# BAD: editing this function every time marketing invents a promo risks breaking existing ones!
def calc_total(amount: float, promo: str) -> float:
    if promo == "NONE":
        return amount
    elif promo == "FLAT100":
        return max(amount - 100, 0)
    elif promo == "DIWALI20":
        return amount * 0.8
    elif promo == "VIP30":
        return amount * 0.7
    raise ValueError("Unknown promo")
```

## 2. Factory Pattern (Creating Gateways by Name)

### ❌ Bad Code
```python
# BAD: vendor creation duplicated in /checkout, /refund, and Celery workers!
if provider == "razorpay":
    gw = RazorpayAdapter(key="...")
elif provider == "stripe":
    gw = StripeAdapter(secret="...")
```

## 3. Adapter Pattern (Wrapping Weird Vendor APIs)

### ❌ Bad Code
```python
# BAD: vendor-specific method names leak across your whole codebase!
# Switching Twilio -> AWS SNS means editing 30 files!
twilio_client.messages.create(body=msg, to=phone, from_="+123")
```

---

## ✅ Fixed Better Code: Standalone Demo (`demo-09-patterns/`)

```powershell
mkdir demo-09-patterns
cd demo-09-patterns
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install "fastapi[standard]"
```

`main.py`:

```python
from typing import Literal, Protocol
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel, Field


# ============ 1. STRATEGY PATTERN (Discounts) ============
class DiscountStrategy(Protocol):
    def apply(self, amount: float) -> float: ...


class NoDiscount:
    def apply(self, amount: float) -> float:
        return amount


class FlatDiscount:
    def __init__(self, off: float):
        self.off = off

    def apply(self, amount: float) -> float:
        return max(amount - self.off, 0.0)


class PercentDiscount:
    def __init__(self, percent: float):
        self.percent = percent

    def apply(self, amount: float) -> float:
        return round(amount * (1 - self.percent / 100), 2)


DISCOUNT_STRATEGIES: dict[str, DiscountStrategy] = {
    "NONE": NoDiscount(),
    "FLAT100": FlatDiscount(100),
    "DIWALI20": PercentDiscount(20),
    "VIP30": PercentDiscount(30),
}


# ============ 2. ADAPTER + 3. FACTORY (Payment Gateways) ============
class PaymentGateway(Protocol):
    def charge(self, amount: float) -> dict: ...


# Pretend these are incompatible 3rd-party SDKs:
class RazorpaySDK:
    def create_inr_order(self, paise: int) -> str:
        return f"rzp_order_{paise}"


class StripeSDK:
    def make_payment_intent(self, amount_cents: int) -> str:
        return f"pi_stripe_{amount_cents}"


# Clean Adapters expose ONE uniform .charge(amount) interface!
class RazorpayAdapter:
    def __init__(self):
        self.sdk = RazorpaySDK()

    def charge(self, amount: float) -> dict:
        tx_id = self.sdk.create_inr_order(int(amount * 100))
        return {"provider": "razorpay", "tx_id": tx_id, "charged": amount}


class StripeAdapter:
    def __init__(self):
        self.sdk = StripeSDK()

    def charge(self, amount: float) -> dict:
        tx_id = self.sdk.make_payment_intent(int(amount * 100))
        return {"provider": "stripe", "tx_id": tx_id, "charged": amount}


# Factory centralizes gateway creation in ONE place!
def get_payment_gateway(provider: str) -> PaymentGateway:
    registry = {
        "razorpay": RazorpayAdapter,
        "stripe": StripeAdapter,
    }
    cls = registry.get(provider)
    if not cls:
        raise ValueError(f"Unsupported payment provider: {provider}")
    return cls()


# ============ FastAPI Endpoint ============
app = FastAPI(title="Demo 9 - Strategy, Factory & Adapter")


class CheckoutIn(BaseModel):
    amount: float = Field(gt=0)
    promo: str = "NONE"
    provider: Literal["razorpay", "stripe"] = "razorpay"


@app.post("/checkout")
def checkout(payload: CheckoutIn):
    strategy = DISCOUNT_STRATEGIES.get(payload.promo.upper())
    if not strategy:
        raise HTTPException(status_code=400, detail=f"Unknown promo code: {payload.promo}")

    final_amount = strategy.apply(payload.amount)
    gateway = get_payment_gateway(payload.provider)
    receipt = gateway.charge(final_amount)
    return {"original": payload.amount, "promo": payload.promo.upper(), **receipt}
```

## Run & Test

```bash
fastapi dev main.py
```

```bash
# Strategy: DIWALI20 + Factory/Adapter: razorpay
curl -X POST http://127.0.0.1:8000/checkout \
  -H "Content-Type: application/json" \
  -d '{"amount": 1000, "promo": "DIWALI20", "provider": "razorpay"}'

# Same endpoint, swap provider to stripe with ZERO route changes!
curl -X POST http://127.0.0.1:8000/checkout \
  -H "Content-Type: application/json" \
  -d '{"amount": 1000, "promo": "VIP30", "provider": "stripe"}'
```

### Real-World Interview Summary
* **Strategy:** Swap algorithms cleanly (discounts, tax rules, ranking scores).
* **Factory:** Centralize creating objects (payment gateways, storage backends, email providers).
* **Adapter:** Shield your core app from vendor-specific SDK quirks (Stripe, Razorpay, Twilio, AWS S3).
