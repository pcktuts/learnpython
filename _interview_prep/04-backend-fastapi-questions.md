---
layout: page
title: Backend & FastAPI Concepts
permalink: /interview-prep/backend/
nav_order: 5
---

# Backend & FastAPI Interview Questions

---

### 1. What makes an API RESTful?
<details markdown="1">
<summary>Show Answer</summary>

Resource-based noun URLs (`/jobs`, `/jobs/1`), standard HTTP methods (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`), proper HTTP status codes, JSON representation, and **stateless** requests (no server-side session memory required between calls).

</details>

### 2. `PUT` vs `PATCH`?
<details markdown="1">
<summary>Show Answer</summary>

* **`PUT`**: replaces the **entire** resource.
* **`PATCH`**: updates **only** the fields provided (in FastAPI: `payload.model_dump(exclude_unset=True)`).

</details>

### 3. `401 Unauthorized` vs `403 Forbidden`?
<details markdown="1">
<summary>Show Answer</summary>

* **`401`**: *Authentication failed* — missing, invalid, or expired credentials/token.
* **`403`**: *Authorization failed* — logged in validly, but lacks role/ownership permission (e.g., candidate trying to post a job).

</details>

### 4. How does JWT authentication work? Is it encrypted?
<details markdown="1">
<summary>Show Answer</summary>

On login, the server signs a token (`header.payload.signature`) with `SECRET_KEY`. The client sends `Authorization: Bearer <token>` on future requests, and the server verifies the signature & expiration (`exp`). **No — JWTs are Base64-encoded, NOT encrypted**, so never store secrets or passwords inside the payload!

</details>

### 5. Why hash passwords with Argon2/bcrypt instead of SHA-256?
<details markdown="1">
<summary>Show Answer</summary>

SHA-256 is designed to be **fast** (attackers can try billions of guesses per second on GPUs). **Argon2** and **bcrypt** are intentionally **slow**, memory-hard, and automatically **salted** to resist brute-force and rainbow-table attacks.

</details>

### 6. How do you prevent SQL Injection?
<details markdown="1">
<summary>Show Answer</summary>

* Always use **parameterized queries** (`%s` placeholders in `psycopg`) or ORM bindings (SQLAlchemy).
* **Never** interpolate user input with f-strings.
* For dynamic `ORDER BY` columns/direction (where placeholders don't work), validate strictly against an **allowlist** (`Literal` + dictionary map).

</details>

### 7. What is CORS, and why doesn't `curl` or Postman hit CORS errors?
<details markdown="1">
<summary>Show Answer</summary>

**CORS** (Cross-Origin Resource Sharing) is a **browser security policy** blocking JS on one origin (`localhost:5173`) from reading responses from another (`localhost:8000`) unless the backend sends `Access-Control-Allow-Origin`. `curl`/Postman aren't browsers, so they don't enforce CORS.

</details>

### 8. Offset pagination vs Cursor pagination?
<details markdown="1">
<summary>Show Answer</summary>

* **Offset (`LIMIT 10 OFFSET 100000`)**: easy page numbers (`Page 5 of 20`), but slow on huge tables because Postgres scans and discards skipped rows.
* **Cursor (`WHERE id > last_id ORDER BY id LIMIT 10`)**: fast `O(log n)` via index, ideal for infinite scroll / huge datasets.

</details>

### 9. Why use Alembic instead of `Base.metadata.create_all()`?
<details markdown="1">
<summary>Show Answer</summary>

`create_all()` only creates **missing** tables — it **never** alters existing tables (adding columns, renaming, changing constraints) or rolls back schema changes. **Alembic** tracks versioned, repeatable migrations safely in production.

</details>

### 10. Explain Dependency Injection (`Depends`) in FastAPI.
<details markdown="1">
<summary>Show Answer</summary>

`Depends()` declares reusable per-request logic (DB session `get_db`, JWT auth `get_current_user`, pagination, RBAC `require_role`) that FastAPI runs automatically, caches per request, documents in `/docs`, and lets tests swap cleanly using `app.dependency_overrides`.

</details>

### 11. `127.0.0.1` vs `0.0.0.0`?
<details markdown="1">
<summary>Show Answer</summary>

`127.0.0.1` (`localhost`) accepts connections **only from the same machine/container**. `0.0.0.0` binds to **all network interfaces**, which is required inside Docker containers and cloud hosts so external requests can reach your app.

</details>

### 12. What is idempotency in HTTP?
<details markdown="1">
<summary>Show Answer</summary>

Making the same request multiple times produces the **same server state** as making it once. `GET`, `PUT`, and `DELETE` are idempotent; `POST` (creating a new row each time) is **not** idempotent unless guarded by an idempotency key or `UNIQUE` constraint.

</details>
