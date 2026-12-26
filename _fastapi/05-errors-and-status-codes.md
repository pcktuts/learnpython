---
layout: page
title: Errors & Status Codes
permalink: /fastapi/errors-and-status-codes/
nav_order: 6
---

# Error Handling & Status Codes

A good backend never crashes silently or returns `200 OK` with `{"error": "something broke"}`. Use meaningful **HTTP status codes** and clear JSON messages.

## Raising `HTTPException`

```python
from fastapi import FastAPI, HTTPException, status

app = FastAPI()

items = {1: "Notebook", 2: "Pen"}


@app.get("/items/{item_id}")
def read_item(item_id: int):
    if item_id not in items:
        raise HTTPException(
            status_code=status.HTTP_404_NOT_FOUND,
            detail=f"Item {item_id} not found",
        )
    return {"id": item_id, "name": items[item_id]}
```

Response when requesting `GET /items/99`:

Output (`404 Not Found`)
{: .label .label-red }
```json
{
  "detail": "Item 99 not found"
}
```

## Using Named Constants (`status.HTTP_*`)

Prefer `status.HTTP_404_NOT_FOUND` or `status.HTTP_409_CONFLICT` over memorizing numbers:

| Constant | Code | Example Scenario |
|:---------|:-----|:-----------------|
| `status.HTTP_201_CREATED` | `201` | New user or task created |
| `status.HTTP_204_NO_CONTENT` | `204` | Item deleted |
| `status.HTTP_400_BAD_REQUEST` | `400` | Invalid input rule |
| `status.HTTP_401_UNAUTHORIZED` | `401` | Invalid login / missing token |
| `status.HTTP_403_FORBIDDEN` | `403` | Trying to delete another user's task |
| `status.HTTP_404_NOT_FOUND` | `404` | Record does not exist |
| `status.HTTP_409_CONFLICT` | `409` | Email already registered |

## Custom Exception Handler (Optional)

When you want consistent JSON responses for your own exception classes:

```python
from fastapi import FastAPI, Request
from fastapi.responses import JSONResponse


class OutOfStockError(Exception):
    def __init__(self, product_name: str):
        self.product_name = product_name


app = FastAPI()


@app.exception_handler(OutOfStockError)
async def out_of_stock_handler(request: Request, exc: OutOfStockError):
    return JSONResponse(
        status_code=409,
        content={"detail": f"{exc.product_name} is out of stock"},
    )
```

Best practice
{: .label .label-green }
Never expose raw Python tracebacks, SQL errors, or secret keys in API error responses sent to users. Log internal details on the server and return a clean message.

---

## Run & Test

Save the snippet in `main.py` (with `.venv` activated) and start the server:

```bash
fastapi dev main.py
```

Test both a valid item and a missing item in **http://127.0.0.1:8000/docs** or with `curl -i`:

```bash
curl -i http://127.0.0.1:8000/items/1    # 200 OK
curl -i http://127.0.0.1:8000/items/99   # 404 Not Found
```
