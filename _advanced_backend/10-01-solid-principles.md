---
layout: page
title: SOLID Principles
permalink: /advanced-backend/solid-principles/
nav_order: 11
---

# Demo 10: SOLID Principles (Plain English + Bad vs Fixed)

**SOLID** is 5 practical guidelines for writing code that stays **easy to read, test, and change** as a project grows — and one of the most common backend interview topics!

![Visual guide to all five SOLID principles — Single Responsibility, Open/Closed, Liskov Substitution, Interface Segregation, and Dependency Inversion — with bad vs fixed summaries and LPM watermark]({{ '/assets/images/adv-solid-principles.svg' | relative_url }})

*(Click the diagram to zoom full-screen.)*

| Letter | Principle | One-Line Meaning |
|:-------|:----------|:-----------------|
| **S** | **Single Responsibility** | One class = one clear job (one reason to change) |
| **O** | **Open / Closed** | Add new behavior by **adding** code, not hacking existing code |
| **L** | **Liskov Substitution** | Any subclass must work safely wherever its parent is expected |
| **I** | **Interface Segregation** | Small, focused interfaces — never force empty dummy methods |
| **D** | **Dependency Inversion** | Depend on **abstractions** (`Protocol`), not hardcoded concrete tools |

---

## S — Single Responsibility Principle (SRP)

### ❌ Bad: One class saves users, sends emails, AND writes reports
```python
class UserManagerBad:
    def register(self, email: str):
        print(f"Saving {email} to DB")        # Reason 1 to change: DB
        print(f"Sending SMTP to {email}")     # Reason 2 to change: Email vendor
        print(f"Appending PDF report line")   # Reason 3 to change: Reporting
```

### ✅ Fixed: Each class has one clear job
```python
class UserRepo:
    def save(self, email: str) -> None:
        print(f"[DB] Saved {email}")


class WelcomeMailer:
    def send(self, email: str) -> None:
        print(f"[EMAIL] Sent welcome email to {email}")


class SignupService:
    def __init__(self, repo: UserRepo, mailer: WelcomeMailer):
        self.repo = repo
        self.mailer = mailer

    def register(self, email: str) -> None:
        self.repo.save(email)
        self.mailer.send(email)
```

---

## O — Open / Closed Principle (OCP)

> *Open for extension, closed for modification.*

### ❌ Bad: Editing `if/elif` every time a new tax/shipping rule arrives
```python
def shipping_cost_bad(order_type: str) -> int:
    if order_type == "standard":
        return 50
    elif order_type == "express":
        return 150
    raise ValueError("Unknown type")
```

### ✅ Fixed: Add a new class without touching existing logic
```python
from typing import Protocol


class ShippingRule(Protocol):
    def cost(self) -> int: ...


class StandardShipping:
    def cost(self) -> int:
        return 50


class ExpressShipping:
    def cost(self) -> int:
        return 150


class SameDayShipping:  # New feature added WITHOUT editing old classes!
    def cost(self) -> int:
        return 250


def checkout_shipping(rule: ShippingRule) -> int:
    return rule.cost()
```

---

## L — Liskov Substitution Principle (LSP)

> *If code expects a parent type, any child/implementation must behave without surprising crashes.*

### ❌ Bad: `GuestUser` breaks callers expecting `save()` to work
```python
class AccountBad:
    def save(self) -> None:
        print("Saved account")


class ReadOnlyGuestBad(AccountBad):
    def save(self) -> None:
        raise NotImplementedError("Guests cannot be saved!")  # Surprising crash!
```

### ✅ Fixed: Model capabilities honestly with separate types
```python
class ReadableAccount(Protocol):
    def view_profile(self) -> str: ...


class SaveableAccount(ReadableAccount, Protocol):
    def save(self) -> None: ...


class GuestViewer:
    def view_profile(self) -> str:
        return "Guest (read-only)"


class RegisteredUser:
    def view_profile(self) -> str:
        return "Registered User"

    def save(self) -> None:
        print("[DB] Saved registered user profile")
```

---

## I — Interface Segregation Principle (ISP)

> *Don't force a class to implement methods it doesn't use.*

### ❌ Bad: A simple `SMSNotifier` forced to implement `send_email` & `send_push`
```python
class FatNotifierBad(Protocol):
    def send_email(self, msg: str) -> None: ...
    def send_sms(self, msg: str) -> None: ...
    def send_push(self, msg: str) -> None: ...
```

### ✅ Fixed: Small, focused protocols
```python
class EmailSender(Protocol):
    def send_email(self, msg: str) -> None: ...


class SmsSender(Protocol):
    def send_sms(self, msg: str) -> None: ...


class TwilioSms:
    def send_sms(self, msg: str) -> None:
        print(f"[SMS] {msg}")
```

---

## D — Dependency Inversion Principle (DIP)

> *High-level business logic should depend on abstractions (`Protocol`), not hardcoded low-level libraries.*

### ❌ Bad: `AlertService` hardcoded to `EmailClient` (impossible to swap or test!)
```python
class EmailClient:
    def send(self, msg: str) -> None:
        print(f"[SMTP] {msg}")


class AlertServiceBad:
    def __init__(self):
        self.client = EmailClient()  # Tightly coupled!

    def notify(self, msg: str) -> None:
        self.client.send(msg)
```

### ✅ Fixed: Inject any `Notifier` matching the protocol
```python
class Notifier(Protocol):
    def send(self, msg: str) -> None: ...


class SlackNotifier:
    def send(self, msg: str) -> None:
        print(f"[SLACK] {msg}")


class ConsoleNotifier:
    def send(self, msg: str) -> None:
        print(f"[TEST] {msg}")


class AlertService:
    def __init__(self, notifier: Notifier):
        self.notifier = notifier

    def notify(self, msg: str) -> None:
        self.notifier.send(msg)
```

---

## Standalone Runnable Demo (`demo-10-solid/solid_demo.py`)

```powershell
mkdir demo-10-solid
cd demo-10-solid
```

Save all the ✅ **Fixed** snippets above into `solid_demo.py` and append:

```python
if __name__ == "__main__":
    print("--- S: Single Responsibility ---")
    SignupService(UserRepo(), WelcomeMailer()).register("anu@example.com")

    print("--- O: Open/Closed ---")
    print("Shipping cost:", checkout_shipping(SameDayShipping()))

    print("--- L: Liskov Substitution ---")
    for acc in (GuestViewer(), RegisteredUser()):
        print(acc.view_profile())

    print("--- I: Interface Segregation ---")
    TwilioSms().send_sms("OTP is 482910")

    print("--- D: Dependency Inversion ---")
    AlertService(SlackNotifier()).notify("Deploy finished!")
    AlertService(ConsoleNotifier()).notify("Unit test alert!")
```

Run it (zero external packages required!):

```bash
python solid_demo.py
```

Expected Output
{: .label .label-green }
```text
--- S: Single Responsibility ---
[DB] Saved anu@example.com
[EMAIL] Sent welcome email to anu@example.com
--- O: Open/Closed ---
Shipping cost: 250
--- L: Liskov Substitution ---
Guest (read-only)
Registered User
--- I: Interface Segregation ---
[SMS] OTP is 482910
--- D: Dependency Inversion ---
[SLACK] Deploy finished!
[TEST] Unit test alert!
```

> **Remember:** SOLID is a **guideline, not a religion**. Don't create 12 files for a 20-line script — apply each principle when code actually starts getting rigid, duplicated, or hard to test!
