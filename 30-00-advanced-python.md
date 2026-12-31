---
layout: page
title: "Advanced Python"
permalink: /advanced-python/
nav_order: 31
has_children: true
---

# Advanced Python (Learn After Core Python)

These 4 topics are **not required** to finish the [Final Assignment]({{ '/final-assignment/' | relative_url }}) — finish Core Python and your Contact Manager project first!

Come back to this section right before starting **FastAPI**, **PostgreSQL ORM**, and **`pytest`**, because you'll see every single one of these concepts in real production code:

| Lesson | Where You'll Use It Next |
|:-------|:-------------------------|
| [Decorators]({{ '/decorators/' | relative_url }}) | `@app.get("/")` in FastAPI, `@dataclass`, `@pytest.fixture` |
| [Generators & `yield`]({{ '/generators-yield/' | relative_url }}) | FastAPI `get_db()` dependency (`yield db`), large CSV/log streams |
| [Basic `async` & `await`]({{ '/basic-async-await/' | relative_url }}) | FastAPI `async def` endpoints & concurrent API calls |
| [Context Managers (`with`)]({{ '/context-managers/' | relative_url }}) | Files, database transactions, thread locks & cleanup |
