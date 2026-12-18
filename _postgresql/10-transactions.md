---
layout: page
title: Transactions
permalink: /postgresql/transactions/
nav_order: 12
---

# Transactions (`BEGIN`, `COMMIT`, `ROLLBACK`)

A **transaction** groups multiple SQL statements into a single **all-or-nothing** unit of work. Either **all** statements succeed together, or **none** of them take effect.

Think of transferring money from Anu's bank account to Rahul's account:
1. Deduct `200` from Anu.
2. Add `200` to Rahul.

If the server crashes after step 1 without a transaction, Anu loses money and Rahul never receives it. A transaction prevents that.

---

## Setup a Small `accounts` Table

Run this in `college_db` (or any practice database) to try transactions:

```sql
DROP TABLE IF EXISTS accounts;

CREATE TABLE accounts (
    account_id SERIAL PRIMARY KEY,
    owner VARCHAR(50) NOT NULL,
    balance NUMERIC(10, 2) NOT NULL CHECK (balance >= 0)
);

INSERT INTO accounts (owner, balance) VALUES
    ('Anu', 1000.00),
    ('Rahul', 500.00);

SELECT * FROM accounts ORDER BY account_id;
```

Output
{: .label .label-green }
```text
 account_id | owner | balance 
------------+-------+---------
          1 | Anu   | 1000.00
          2 | Rahul |  500.00
```

---

## 1. Successful Transaction (`BEGIN` → `COMMIT`)

* `BEGIN;` starts a transaction.
* `COMMIT;` saves all changes permanently.

```sql
BEGIN;

UPDATE accounts SET balance = balance - 200 WHERE owner = 'Anu';
UPDATE accounts SET balance = balance + 200 WHERE owner = 'Rahul';

COMMIT;

SELECT * FROM accounts ORDER BY account_id;
```

Output
{: .label .label-green }
```text
 account_id | owner | balance 
------------+-------+---------
          1 | Anu   |  800.00
          2 | Rahul |  700.00
```

---

## 2. Cancelling Changes (`ROLLBACK`)

If something goes wrong before `COMMIT;`, run `ROLLBACK;` to undo **every** change made since `BEGIN;`:

```sql
BEGIN;

UPDATE accounts SET balance = balance - 500 WHERE owner = 'Anu';
-- Decide to cancel before committing
ROLLBACK;

SELECT * FROM accounts ORDER BY account_id;
```

Output
{: .label .label-green }
```text
 account_id | owner | balance 
------------+-------+---------
          1 | Anu   |  800.00
          2 | Rahul |  700.00
```

Notice Anu's balance is still `800.00` — the uncommitted deduction was completely undone.

---

## 3. Why Transactions Matter (Automatic Safety)

Suppose Anu tries to transfer `5000.00` (more than her `800.00` balance). Step 1 fails the `CHECK (balance >= 0)` constraint, so you `ROLLBACK;` and neither account is modified in an inconsistent state.

## ACID in Simple Words
PostgreSQL transactions follow **ACID** guarantees:
* **Atomicity:** All steps succeed or all roll back.
* **Consistency:** Constraints (`CHECK`, `FOREIGN KEY`, `UNIQUE`) are always respected.
* **Isolation:** Concurrent users do not see half-finished transactions.
* **Durability:** Once `COMMIT` finishes, data is safely saved on disk.
