---
layout: page
title: "Mini Project: Bank Account System"
permalink: /oop-bank-account-project/
nav_order: 7
parent: Object Oriented Programming
---

# OOP Mini Project 1: Bank Account System

Practice **Encapsulation**, **Inheritance**, **Polymorphism**, and **Composition** by building a clean console banking system.

## OOP Concepts You Will Use
* **Encapsulation:** Protect `_balance` so nobody can set `acc._balance = -99999`; expose read-only `@property balance`.
* **Inheritance:** `SavingsAccount` (adds interest) and `CurrentAccount` (allows overdraft limit) inherit from `BankAccount`.
* **Polymorphism:** Both override `withdraw()` with their own rules — `Bank.transfer()` works identically with either account type!
* **Composition:** `Bank` manages multiple account objects and transaction histories.

## Requirements
1. Create accounts (**Savings** or **Current**).
2. Deposit money (reject `<= 0`).
3. Withdraw money (`SavingsAccount` blocks going below `0`; `CurrentAccount` allows overdraft up to `overdraft_limit`).
4. Transfer money between two accounts safely.
5. Apply monthly interest to all `SavingsAccount`s and print account statements.

---

## Sample Output

```text
Transferred ₹2500.00 from SB001 to CA001.

--- SB001 | Anu Menon (SavingsAccount) ---
  -₹2500.00 (Withdraw)
  +₹300.00 (Interest)
Current Balance: ₹7800.00

--- CA001 | Rahul Nair (CurrentAccount) ---
  +₹2500.00 (Deposit)
  -₹6000.00 (Withdraw)
Current Balance: ₹-1500.00
```

---

## Solution

Try building `bank_app.py` yourself first before clicking **Show Solution**!

<details markdown="1">
<summary>Show Solution</summary>

```python
class BankAccount:
    def __init__(self, account_no: str, owner: str, balance: float = 0.0):
        self.account_no = account_no
        self.owner = owner
        self._balance = float(balance)
        self._transactions: list[str] = []

    @property
    def balance(self) -> float:
        return self._balance

    def deposit(self, amount: float) -> None:
        if amount <= 0:
            raise ValueError("Deposit amount must be greater than 0.")
        self._balance += amount
        self._transactions.append(f"+₹{amount:.2f} (Deposit)")

    def withdraw(self, amount: float) -> None:
        if amount <= 0:
            raise ValueError("Withdrawal amount must be greater than 0.")
        if amount > self._balance:
            raise ValueError("Insufficient balance.")
        self._balance -= amount
        self._transactions.append(f"-₹{amount:.2f} (Withdraw)")

    def show_statement(self) -> None:
        print(f"\n--- {self.account_no} | {self.owner} ({type(self).__name__}) ---")
        if not self._transactions:
            print("No transactions yet.")
        for entry in self._transactions:
            print(f"  {entry}")
        print(f"Current Balance: ₹{self._balance:.2f}")

    def __str__(self) -> str:
        return f"[{self.account_no}] {self.owner} — ₹{self._balance:.2f}"


class SavingsAccount(BankAccount):
    def __init__(self, account_no: str, owner: str, balance: float = 0.0, interest_rate: float = 0.04):
        super().__init__(account_no, owner, balance)
        self.interest_rate = interest_rate

    def add_interest(self) -> None:
        interest = round(self._balance * self.interest_rate, 2)
        if interest > 0:
            self._balance += interest
            self._transactions.append(f"+₹{interest:.2f} (Interest)")


class CurrentAccount(BankAccount):
    def __init__(self, account_no: str, owner: str, balance: float = 0.0, overdraft_limit: float = 5000.0):
        super().__init__(account_no, owner, balance)
        self.overdraft_limit = overdraft_limit

    def withdraw(self, amount: float) -> None:
        if amount <= 0:
            raise ValueError("Withdrawal amount must be greater than 0.")
        if amount > self._balance + self.overdraft_limit:
            raise ValueError("Exceeds overdraft limit.")
        self._balance -= amount
        self._transactions.append(f"-₹{amount:.2f} (Withdraw)")


class Bank:
    def __init__(self, name: str):
        self.name = name
        self._accounts: dict[str, BankAccount] = {}

    def open_account(self, account: BankAccount) -> None:
        if account.account_no in self._accounts:
            raise ValueError(f"Account {account.account_no} already exists.")
        self._accounts[account.account_no] = account

    def get_account(self, account_no: str) -> BankAccount:
        acc = self._accounts.get(account_no)
        if not acc:
            raise ValueError(f"Account {account_no} not found.")
        return acc

    def transfer(self, from_no: str, to_no: str, amount: float) -> None:
        sender = self.get_account(from_no)
        receiver = self.get_account(to_no)
        sender.withdraw(amount)
        receiver.deposit(amount)
        print(f"Transferred ₹{amount:.2f} from {from_no} to {to_no}.")

    def apply_interest_to_all(self) -> None:
        for acc in self._accounts.values():
            if isinstance(acc, SavingsAccount):
                acc.add_interest()


if __name__ == "__main__":
    bank = Bank("LPM Bank")
    anu = SavingsAccount("SB001", "Anu Menon", 10000)
    rahul = CurrentAccount("CA001", "Rahul Nair", 2000, overdraft_limit=5000)

    bank.open_account(anu)
    bank.open_account(rahul)

    bank.transfer("SB001", "CA001", 2500)
    rahul.withdraw(6000)  # Uses overdraft safely!
    bank.apply_interest_to_all()

    anu.show_statement()
    rahul.show_statement()
```

### Run It Locally

```bash
python bank_app.py
```

</details>
