---
layout: page
title: Constraints
permalink: /postgresql/constraints/
nav_order: 1
parent: Databases & Tables
---

# Constraints

**Constraints** are rules enforced by PostgreSQL on table columns to keep your data clean and valid. If an `INSERT` or `UPDATE` breaks a constraint, PostgreSQL rejects it with an error.

## Common Constraints

| Constraint | Meaning |
|:-----------|:--------|
| `NOT NULL` | Column cannot be empty (`NULL`) |
| `UNIQUE` | Every value in this column must be different |
| `PRIMARY KEY` | Uniquely identifies each row (`NOT NULL` + `UNIQUE`) |
| `CHECK` | Value must satisfy a boolean condition |
| `DEFAULT` | Sets a fallback value when none is provided |
| `FOREIGN KEY` | Links to a valid `PRIMARY KEY` in another table |

---

## Example: Creating Tables with Constraints

```sql
CREATE TABLE categories (
    category_id SERIAL PRIMARY KEY,
    name VARCHAR(50) NOT NULL UNIQUE
);

CREATE TABLE products (
    product_id SERIAL PRIMARY KEY,
    title VARCHAR(100) NOT NULL,
    sku VARCHAR(30) UNIQUE,
    price NUMERIC(10, 2) NOT NULL CHECK (price > 0),
    in_stock BOOLEAN NOT NULL DEFAULT TRUE,
    category_id INT REFERENCES categories(category_id)
);
```

---

## Testing Constraints (Valid vs Invalid Inserts)

First insert a valid category and product:

```sql
INSERT INTO categories (name) VALUES ('Electronics');

INSERT INTO products (title, sku, price, category_id)
VALUES ('Wireless Mouse', 'MSE-001', 799.00, 1);

SELECT product_id, title, price, in_stock FROM products;
```

Output
{: .label .label-green }
```text
 product_id |     title      | price  | in_stock 
------------+----------------+--------+----------
          1 | Wireless Mouse | 799.00 | t
```

### 1. Violating `CHECK (price > 0)`

error
{: .label .label-red }
```sql
INSERT INTO products (title, sku, price, category_id)
VALUES ('Broken Item', 'BRK-001', -50.00, 1);
```

Output
{: .label .label-red }
```text
ERROR:  new row for relation "products" violates check constraint "products_price_check"
DETAIL:  Failing row contains (2, Broken Item, BRK-001, -50.00, t, 1).
```

### 2. Violating `UNIQUE`

error
{: .label .label-red }
```sql
INSERT INTO products (title, sku, price, category_id)
VALUES ('Another Mouse', 'MSE-001', 999.00, 1);
```

Output
{: .label .label-red }
```text
ERROR:  duplicate key value violates unique constraint "products_sku_key"
DETAIL:  Key (sku)=(MSE-001) already exists.
```

### 3. Violating `FOREIGN KEY`

error
{: .label .label-red }
```sql
INSERT INTO products (title, sku, price, category_id)
VALUES ('Keyboard', 'KBD-001', 1499.00, 999);
```

Output
{: .label .label-red }
```text
ERROR:  insert or update on table "products" violates foreign key constraint "products_category_id_fkey"
DETAIL:  Key (category_id)=(999) is not present in table "categories".
```
