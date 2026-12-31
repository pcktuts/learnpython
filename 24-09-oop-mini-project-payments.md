---
layout: page
title: "Mini Project: Payment & Order System"
permalink: /oop-payment-project/
nav_order: 9
parent: Object Oriented Programming
---

# OOP Mini Project 3: E-Commerce Order & Payment System

Practice **Abstraction (`ABC` + `@abstractmethod`)**, **Polymorphism**, **Composition**, and **`@staticmethod`** — this is the exact pattern used in real backend checkout systems!

## OOP Concepts You Will Use
* **Abstraction:** `PaymentMethod(ABC)` enforces that *every* payment provider implements `pay(amount) -> str`.
* **Polymorphism:** `CheckoutService.process()` works identically with `UPIPayment`, `CardPayment`, or `WalletPayment` — no giant `if/elif` chains!
* **Composition:** `Order` holds a list of `CartItem` objects (each linking a `Product` + `quantity`).
* **`@staticmethod`:** Clean helper for formatting INR currency.

## Requirements
1. Model `Product`, `CartItem`, and `Order` (calculates subtotal, GST 18%, and grand total).
2. Create an abstract `PaymentMethod` class with 3 concrete subclasses (`UPIPayment`, `CardPayment`, `WalletPayment`).
3. Validate each payment method (e.g., UPI must contain `@`, Card must be 16 digits, Wallet must have enough balance).
4. Process checkout via `CheckoutService` and print an itemized receipt.

---

## Sample Output

```text
=== Receipt: ORD-101 (Anu Menon) ===
  Wireless Mouse x2 = ₹1,598.00
  Mechanical Keyboard x1 = ₹2,499.00
Subtotal: ₹4,097.00
GST (18%): ₹737.46
Total: ₹4,834.46
Payment: Paid ₹4834.46 via UPI (anu@okaxis)

=== Receipt: ORD-102 (Kiran Raj) ===
  Wireless Mouse x1 = ₹799.00
Subtotal: ₹799.00
GST (18%): ₹143.82
Total: ₹942.82
Payment: Paid ₹942.82 via Kiran's Wallet (Remaining: ₹1057.18)
```

---

## Solution

Try building `checkout_app.py` yourself first before clicking **Show Solution**!

<details markdown="1">
<summary>Show Solution</summary>

```python
from abc import ABC, abstractmethod
from dataclasses import dataclass


class PaymentMethod(ABC):
    @abstractmethod
    def pay(self, amount: float) -> str:
        """Charge amount and return a receipt message."""


class UPIPayment(PaymentMethod):
    def __init__(self, upi_id: str):
        if "@" not in upi_id:
            raise ValueError("Invalid UPI ID.")
        self.upi_id = upi_id

    def pay(self, amount: float) -> str:
        return f"Paid ₹{amount:.2f} via UPI ({self.upi_id})"


class CardPayment(PaymentMethod):
    def __init__(self, card_number: str):
        digits = card_number.replace(" ", "")
        if len(digits) != 16 or not digits.isdigit():
            raise ValueError("Card number must be 16 digits.")
        self._last4 = digits[-4:]

    def pay(self, amount: float) -> str:
        return f"Paid ₹{amount:.2f} via Card (**** **** **** {self._last4})"


class WalletPayment(PaymentMethod):
    def __init__(self, owner: str, balance: float):
        self.owner = owner
        self._balance = balance

    def pay(self, amount: float) -> str:
        if amount > self._balance:
            raise ValueError("Insufficient wallet balance.")
        self._balance -= amount
        return f"Paid ₹{amount:.2f} via {self.owner}'s Wallet (Remaining: ₹{self._balance:.2f})"


@dataclass
class Product:
    name: str
    price: float


@dataclass
class CartItem:
    product: Product
    quantity: int

    @property
    def line_total(self) -> float:
        return self.product.price * self.quantity


class Order:
    GST_RATE = 0.18

    def __init__(self, order_id: str, customer: str):
        self.order_id = order_id
        self.customer = customer
        self._items: list[CartItem] = []

    def add_item(self, product: Product, quantity: int = 1) -> None:
        if quantity <= 0:
            raise ValueError("Quantity must be positive.")
        self._items.append(CartItem(product, quantity))

    @property
    def subtotal(self) -> float:
        return sum(item.line_total for item in self._items)

    @property
    def tax(self) -> float:
        return round(self.subtotal * self.GST_RATE, 2)

    @property
    def grand_total(self) -> float:
        return round(self.subtotal + self.tax, 2)

    @staticmethod
    def format_inr(amount: float) -> str:
        return f"₹{amount:,.2f}"

    def print_receipt(self, payment_receipt: str) -> None:
        print(f"\n=== Receipt: {self.order_id} ({self.customer}) ===")
        for item in self._items:
            print(f"  {item.product.name} x{item.quantity} = {self.format_inr(item.line_total)}")
        print(f"Subtotal: {self.format_inr(self.subtotal)}")
        print(f"GST (18%): {self.format_inr(self.tax)}")
        print(f"Total: {self.format_inr(self.grand_total)}")
        print(f"Payment: {payment_receipt}")


class CheckoutService:
    def process(self, order: Order, method: PaymentMethod) -> None:
        if not order._items:
            raise ValueError("Cannot checkout an empty order.")
        receipt = method.pay(order.grand_total)
        order.print_receipt(receipt)


if __name__ == "__main__":
    mouse = Product("Wireless Mouse", 799.0)
    keyboard = Product("Mechanical Keyboard", 2499.0)

    order1 = Order("ORD-101", "Anu Menon")
    order1.add_item(mouse, 2)
    order1.add_item(keyboard, 1)

    service = CheckoutService()
    service.process(order1, UPIPayment("anu@okaxis"))

    order2 = Order("ORD-102", "Kiran Raj")
    order2.add_item(mouse, 1)
    service.process(order2, WalletPayment("Kiran", balance=2000.0))
```

### Run It Locally

```bash
python checkout_app.py
```

</details>
