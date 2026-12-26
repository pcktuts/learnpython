---
layout: page
title: Practice Problems
permalink: /fastapi/practice-problems/
nav_order: 13
---

# Practice Problems (FastAPI)

Try building each endpoint yourself and testing it in `/docs` before opening the solution.

### How to Run Any Solution
Activate your virtual environment, save the code into `main.py`, and run:

```bash
fastapi dev main.py
```

Then open **http://127.0.0.1:8000/docs** to test each endpoint interactively.

---

## Problem 1: Query Parameter Calculator
Create `GET /calc` that accepts two floats (`a`, `b`) and an `op` query parameter (`add`, `sub`, `mul`, `div`). Return `400` if dividing by zero or if `op` is invalid.

<details markdown="1">
<summary>Show Solution</summary>

```python
from fastapi import FastAPI, HTTPException

app = FastAPI()


@app.get("/calc")
def calculate(a: float, b: float, op: str = "add"):
    if op == "add":
        return {"result": a + b}
    if op == "sub":
        return {"result": a - b}
    if op == "mul":
        return {"result": a * b}
    if op == "div":
        if b == 0:
            raise HTTPException(status_code=400, detail="Cannot divide by zero")
        return {"result": a / b}
    raise HTTPException(status_code=400, detail="Invalid operation")
```

</details>

---

## Problem 2: Notes Schema Validation
Write `NoteCreate` and `NoteOut` Pydantic models where:
* `title` is required (`3–80` characters)
* `body` is required (at least `5` characters)
* `tags` defaults to an empty list `[]`
* `NoteOut` includes `id: int`

<details markdown="1">
<summary>Show Solution</summary>

```python
from pydantic import BaseModel, Field


class NoteCreate(BaseModel):
    title: str = Field(min_length=3, max_length=80)
    body: str = Field(min_length=5)
    tags: list[str] = Field(default_factory=list)


class NoteOut(NoteCreate):
    id: int
```

</details>

---

## Problem 3: Filtering & Pagination Dependency
Build a reusable `Depends` function for `skip` (`>= 0`) and `limit` (`1..50`) and use it on `GET /products` along with an optional `search` query parameter to filter a list of products case-insensitively.

<details markdown="1">
<summary>Show Solution</summary>

```python
from typing import Annotated
from fastapi import Depends, FastAPI, Query

app = FastAPI()

products = ["Laptop", "Mouse", "Keyboard", "Monitor", "USB Hub"]


def pagination(
    skip: int = Query(default=0, ge=0),
    limit: int = Query(default=3, ge=1, le=50),
):
    return skip, limit


@app.get("/products")
def list_products(
    page: Annotated[tuple[int, int], Depends(pagination)],
    search: str | None = None,
):
    skip, limit = page
    result = products
    if search:
        result = [p for p in result if search.lower() in p.lower()]
    return result[skip : skip + limit]
```

</details>

---

## Problem 4: Protected Admin-Only Route
Write a dependency `require_admin` that reuses `get_current_user` and raises `403 Forbidden` if `user.is_admin` is `False`.

<details markdown="1">
<summary>Show Solution</summary>

```python
from typing import Annotated
from fastapi import Depends, HTTPException, status


def require_admin(user: Annotated[User, Depends(get_current_user)]) -> User:
    if not user.is_admin:
        raise HTTPException(
            status_code=status.HTTP_403_FORBIDDEN,
            detail="Admin access required",
        )
    return user


@app.get("/admin/stats")
def admin_stats(admin: Annotated[User, Depends(require_admin)]):
    return {"message": f"Welcome admin {admin.email}"}
```

</details>

---

## Problem 5: Books & Authors SQLAlchemy Models (`1:N`)
Define SQLAlchemy 2.0 `Author` and `Book` models where one author can write many books (`author_id` foreign key on `books`).

<details markdown="1">
<summary>Show Solution</summary>

```python
from sqlalchemy import ForeignKey, String
from sqlalchemy.orm import Mapped, mapped_column, relationship
from app.database import Base


class Author(Base):
    __tablename__ = "authors"

    id: Mapped[int] = mapped_column(primary_key=True)
    name: Mapped[str] = mapped_column(String(100), nullable=False)
    books: Mapped[list["Book"]] = relationship(back_populates="author")


class Book(Base):
    __tablename__ = "books"

    id: Mapped[int] = mapped_column(primary_key=True)
    title: Mapped[str] = mapped_column(String(150), nullable=False)
    author_id: Mapped[int] = mapped_column(ForeignKey("authors.id"), nullable=False)
    author: Mapped[Author] = relationship(back_populates="books")
```

</details>
