---
layout: page
title: Database Design
permalink: /postgresql/database-design/
nav_order: 11
---

# How to Design a Database (From Requirement to Schema)

Writing `CREATE TABLE` is easy — the real skill is deciding **which tables to create**, **what columns they need**, and **how they connect** based on a real-world requirement.

Let's walk through a repeatable 5-step process using a beginner-friendly example.

---

## Sample Requirement: Online Store

> *"We want to build a small online store. Customers sign up with their name and a unique email. We sell products with a name, price, and stock count. A customer can place many orders, and each order can include multiple products with quantities."*

---

## Step 1: Find the Entities (Nouns → Tables)

Read the requirement and underline the main "things" (nouns) you need to store:

* **Customer** → `customers` table
* **Product** → `products` table
* **Order** → `orders` table

## Step 2: List Attributes & Constraints (Details → Columns)

For each table, list its fields and choose clean data types and constraints:

| Table | Columns & Rules |
|:------|:----------------|
| `customers` | `customer_id` (PK), `full_name` (`NOT NULL`), `email` (`NOT NULL`, `UNIQUE`), `created_at` (`DEFAULT CURRENT_TIMESTAMP`) |
| `products` | `product_id` (PK), `product_name` (`NOT NULL`), `price` (`NUMERIC(10, 2)`, `CHECK (price > 0)`), `stock_qty` (`INT`, `CHECK (stock_qty >= 0)`) |
| `orders` | `order_id` (PK), `customer_id` (FK), `order_date` (`DEFAULT CURRENT_DATE`), `status` (`DEFAULT 'pending'`) |

---

## Step 3: Define Relationships (1:N and M:N)

Ask how each pair of tables relates:

1. **Customers ↔ Orders → One-to-Many (`1:N`):**
   One customer can place many orders, but each order belongs to **one** customer.
   * Put the Foreign Key `customer_id` on the **"many"** side (`orders`).
2. **Orders ↔ Products → Many-to-Many (`M:N`):**
   One order can contain many products, and one product can appear in many orders.
   * Relational databases **cannot** connect `M:N` directly with one foreign key.
   * Instead, create a **bridge (junction) table** called `order_items` containing `order_id`, `product_id`, `quantity`, and `unit_price`.

![Online Store ER Diagram showing customers, orders, order_items, and products]({{ '/assets/images/db-design-erd.svg' | relative_url }})

---

## Step 4: Avoid Common Beginner Mistakes

### Mistake 1: Storing Multiple Values in One Column

Bad practice
{: .label .label-red }
```text
order_id | customer_name | products
---------+---------------+------------------------
       1 | Anu Menon     | Mouse (x2), Keyboard (x1)
```

Why it breaks: You cannot easily sum quantities, check product stock, or join with `products`. Always use one row per item in `order_items`!

### Mistake 2: Repeating Customer Info on Every Order

If you store `customer_email` directly inside `orders` instead of using `customer_id`, updating a customer's email requires changing hundreds of old orders.

### Mistake 3: Not Snapshotting `unit_price` in `order_items`

Product prices change over time. Storing `unit_price` inside `order_items` preserves what the customer actually paid on that order date.

---

## Step 5: Write the PostgreSQL Schema & Try It Locally

Create a practice database (`store_db`) and run this complete script:

```sql
DROP TABLE IF EXISTS order_items;
DROP TABLE IF EXISTS orders;
DROP TABLE IF EXISTS products;
DROP TABLE IF EXISTS customers;

CREATE TABLE customers (
    customer_id SERIAL PRIMARY KEY,
    full_name VARCHAR(100) NOT NULL,
    email VARCHAR(120) NOT NULL UNIQUE,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE products (
    product_id SERIAL PRIMARY KEY,
    product_name VARCHAR(100) NOT NULL,
    price NUMERIC(10, 2) NOT NULL CHECK (price > 0),
    stock_qty INT NOT NULL DEFAULT 0 CHECK (stock_qty >= 0)
);

CREATE TABLE orders (
    order_id SERIAL PRIMARY KEY,
    customer_id INT NOT NULL REFERENCES customers(customer_id),
    order_date DATE NOT NULL DEFAULT CURRENT_DATE,
    status VARCHAR(20) NOT NULL DEFAULT 'pending'
        CHECK (status IN ('pending', 'paid', 'shipped', 'cancelled'))
);

CREATE TABLE order_items (
    item_id SERIAL PRIMARY KEY,
    order_id INT NOT NULL REFERENCES orders(order_id) ON DELETE CASCADE,
    product_id INT NOT NULL REFERENCES products(product_id),
    quantity INT NOT NULL CHECK (quantity > 0),
    unit_price NUMERIC(10, 2) NOT NULL CHECK (unit_price > 0),
    UNIQUE (order_id, product_id)
);

-- Seed sample data
INSERT INTO customers (full_name, email) VALUES
    ('Anu Menon', 'anu@example.com'),
    ('Rahul Nair', 'rahul@example.com');

INSERT INTO products (product_name, price, stock_qty) VALUES
    ('Wireless Mouse', 799.00, 25),
    ('Mechanical Keyboard', 2499.00, 10),
    ('USB-C Hub', 1299.00, 15);

-- Anu places Order #1 with 2 Mice and 1 Keyboard
INSERT INTO orders (customer_id, status) VALUES (1, 'paid');
INSERT INTO order_items (order_id, product_id, quantity, unit_price) VALUES
    (1, 1, 2, 799.00),
    (1, 2, 1, 2499.00);

-- Rahul places Order #2 with 1 USB-C Hub
INSERT INTO orders (customer_id, status) VALUES (2, 'pending');
INSERT INTO order_items (order_id, product_id, quantity, unit_price) VALUES
    (2, 3, 1, 1299.00);
```

Now query each order's line items and total bill using `JOIN` and `SUM`:

```sql
SELECT
    o.order_id,
    c.full_name,
    o.status,
    SUM(oi.quantity * oi.unit_price) AS order_total
FROM orders o
INNER JOIN customers c ON o.customer_id = c.customer_id
INNER JOIN order_items oi ON o.order_id = oi.order_id
GROUP BY o.order_id, c.full_name, o.status
ORDER BY o.order_id;
```

Output
{: .label .label-green }
```text
 order_id | full_name  | status  | order_total 
----------+------------+---------+-------------
        1 | Anu Menon  | paid    |     4097.00
        2 | Rahul Nair | pending |     1299.00
```

## Quick Design Checklist
1. Does every table have a **`PRIMARY KEY`**?
2. Is every `1:N` relationship linked with a **`FOREIGN KEY`** on the "many" side?
3. Did you split every `M:N` relationship using a **bridge table**?
4. Did you add **`NOT NULL`**, **`UNIQUE`**, and **`CHECK`** constraints to protect bad data?
