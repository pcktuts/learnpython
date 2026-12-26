---
layout: page
title: RabbitMQ Message Queue
permalink: /advanced-backend/rabbitmq-message-queue/
nav_order: 5
---

# Demo 4: RabbitMQ Work Queue + Dead Letter Queue (DLQ)

![RabbitMQ durable work queue and dead letter queue architecture diagram with LPM watermark]({{ '/assets/images/adv-rabbitmq-dlq.svg' | relative_url }})

## When to Use vs When NOT to Use

| ✅ Good Fit | ❌ Bad Fit |
|:-----------|:----------|
| **Microservices in multiple languages** (Python → Node/Go/Java) | Simple Python-only tasks with status polling (**Celery** is easier) |
| Strict **manual ACK** & **Dead Letter Queues** for failed messages | Replaying weeks of historical event logs (use **Kafka**) |
| Decoupling critical orders/billing from slow downstream consumers | Caching or rate-limiting counters (use **Redis**) |

---

## 1. Start RabbitMQ (With Management UI)

```bash
docker run -d --name lpm-rabbitmq \
  -p 5672:5672 -p 15672:15672 \
  rabbitmq:3-management-alpine
```

Web UI: **http://127.0.0.1:15672** (login: **`guest` / `guest`**).

## 2. Setup Standalone Folder

```powershell
mkdir demo-04-rabbitmq
cd demo-04-rabbitmq
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install "fastapi[standard]" pika
```

## 3. Shared Topology Helper (`broker.py`)

Declares **both** the main durable queue (`orders.process`) and its **Dead Letter Queue** (`orders.dlq`):

```python
import pika

MAIN_QUEUE = "orders.process"
DLX_EXCHANGE = "orders.dlx"
DLQ_QUEUE = "orders.dlq"


def connect_channel():
    conn = pika.BlockingConnection(pika.ConnectionParameters("127.0.0.1"))
    ch = conn.channel()

    # 1. Dead-letter exchange & queue for failed/poison messages
    ch.exchange_declare(exchange=DLX_EXCHANGE, exchange_type="direct", durable=True)
    ch.queue_declare(queue=DLQ_QUEUE, durable=True)
    ch.queue_bind(queue=DLQ_QUEUE, exchange=DLX_EXCHANGE, routing_key=DLQ_QUEUE)

    # 2. Main durable queue wired to route rejected messages to DLQ
    ch.queue_declare(
        queue=MAIN_QUEUE,
        durable=True,
        arguments={
            "x-dead-letter-exchange": DLX_EXCHANGE,
            "x-dead-letter-routing-key": DLQ_QUEUE,
        },
    )
    return conn, ch
```

## 4. `producer.py` (FastAPI Order API)

```python
import json
from datetime import datetime, timezone
import pika
from fastapi import FastAPI, status
from pydantic import BaseModel, EmailStr, Field

from broker import MAIN_QUEUE, connect_channel

app = FastAPI(title="Demo 4 - RabbitMQ Order Producer")
order_seq = 100


class OrderIn(BaseModel):
    customer_email: EmailStr
    item: str = Field(min_length=2)
    amount_inr: int = Field(gt=-1000)  # Intentionally allow negative to test DLQ!


@app.post("/orders", status_code=status.HTTP_202_ACCEPTED)
def place_order(payload: OrderIn):
    global order_seq
    order_seq += 1
    event = {
        "order_id": order_seq,
        "created_at": datetime.now(timezone.utc).isoformat(),
        **payload.model_dump(),
    }

    conn, ch = connect_channel()
    ch.basic_publish(
        exchange="",
        routing_key=MAIN_QUEUE,
        body=json.dumps(event),
        properties=pika.BasicProperties(delivery_mode=2, content_type="application/json"),
    )
    conn.close()
    return {"status": "queued", "queue": MAIN_QUEUE, "order": event}
```

## 5. `consumer.py` (Main Order Worker)

```python
import json
import time
from broker import MAIN_QUEUE, connect_channel


def handle_order(ch, method, properties, body):
    order = json.loads(body)
    print(f"[WORKER] Processing order #{order['order_id']} ({order['item']}, ₹{order['amount_inr']})")

    # Simulate business validation failure -> send to DLQ instead of infinite loop!
    if order["amount_inr"] <= 0:
        print(f"[WORKER] REJECTED invalid order #{order['order_id']} -> routing to orders.dlq")
        ch.basic_nack(delivery_tag=method.delivery_tag, requeue=False)
        return

    time.sleep(2)
    print(f"[WORKER] Order #{order['order_id']} fulfilled! ACK #{method.delivery_tag}")
    ch.basic_ack(delivery_tag=method.delivery_tag)


def main():
    conn, ch = connect_channel()
    ch.basic_qos(prefetch_count=1)  # Fair dispatch across multiple workers
    ch.basic_consume(queue=MAIN_QUEUE, on_message_callback=handle_order)
    print(f"[WORKER] Listening on '{MAIN_QUEUE}'... (Ctrl+C to stop)")
    ch.start_consuming()


if __name__ == "__main__":
    main()
```

## 6. `dlq_consumer.py` (Inspect Failed Orders)

```python
import json
from broker import DLQ_QUEUE, connect_channel


def handle_dead_letter(ch, method, properties, body):
    order = json.loads(body)
    print(f"[DLQ ALERT] Failed order requires dev review: {order}")
    ch.basic_ack(delivery_tag=method.delivery_tag)


def main():
    conn, ch = connect_channel()
    ch.basic_consume(queue=DLQ_QUEUE, on_message_callback=handle_dead_letter)
    print(f"[DLQ] Monitoring '{DLQ_QUEUE}'... (Ctrl+C to stop)")
    ch.start_consuming()


if __name__ == "__main__":
    main()
```

## 7. Run & Test Both Happy Path & DLQ!

```bash
# Terminal 1: FastAPI Producer
fastapi dev producer.py

# Terminal 2: Order Worker
python consumer.py

# Terminal 3: DLQ Monitor
python dlq_consumer.py
```

```bash
# Valid order -> processed & ACKed in Terminal 2
curl -X POST http://127.0.0.1:8000/orders \
  -H "Content-Type: application/json" \
  -d '{"customer_email":"anu@example.com","item":"Keyboard","amount_inr":2499}'

# Poison order (amount <= 0) -> rejected by Terminal 2, appears in Terminal 3 [DLQ ALERT]!
curl -X POST http://127.0.0.1:8000/orders \
  -H "Content-Type: application/json" \
  -d '{"customer_email":"bad@example.com","item":"Broken","amount_inr":-50}'
```

Open **http://127.0.0.1:15672** → **Queues** to watch live message rates on `orders.process` and `orders.dlq`!

## Cleanup

```bash
docker rm -f lpm-rabbitmq
```
