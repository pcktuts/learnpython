---
layout: page
title: Intro to APIs & HTTP
permalink: /fastapi/intro-to-apis-and-http/
nav_order: 2
---

# Introduction to APIs & HTTP

A **backend** runs on a server, protects business rules, talks to a database, and sends data back to clients (web browsers, mobile apps, or other servers). It communicates through an **API** (Application Programming Interface).

```text
Frontend (HTML/CSS/JS or Mobile App)
        │  HTTP Request (e.g. GET /tasks, JSON body)
        ▼
Backend API (FastAPI)
        │  SQL Queries
        ▼
Database (PostgreSQL)
```

## JSON: The Language APIs Speak

Most modern APIs send and receive **JSON** (which looks almost identical to Python dictionaries and lists):

```json
{
  "id": 1,
  "title": "Learn FastAPI",
  "done": false
}
```

---

## REST & HTTP Methods

In **REST APIs**, URLs represent **resources** (nouns like `/tasks`, `/users`) and **HTTP methods** describe the **action**:

| HTTP Method | CRUD Action | Example | Purpose |
|:------------|:------------|:--------|:--------|
| `GET` | Read | `GET /tasks` | Fetch all tasks |
| `GET` | Read | `GET /tasks/1` | Fetch one task |
| `POST` | Create | `POST /tasks` | Create a new task |
| `PUT` | Update (full) | `PUT /tasks/1` | Replace a task |
| `PATCH` | Update (partial) | `PATCH /tasks/1` | Update only changed fields |
| `DELETE` | Delete | `DELETE /tasks/1` | Remove a task |

---

## Essential HTTP Status Codes

| Code | Meaning | When to Return It |
|:-----|:--------|:------------------|
| `200 OK` | Success | `GET`, `PUT`, `PATCH` succeeded |
| `201 Created` | Resource created | `POST` created a new record |
| `204 No Content` | Success, empty body | `DELETE` succeeded |
| `400 Bad Request` | Invalid business rule | e.g., duplicate email on signup |
| `401 Unauthorized` | Not logged in | Missing or expired token |
| `403 Forbidden` | Not allowed | Logged in, but not the owner/admin |
| `404 Not Found` | Missing resource | Task ID does not exist |
| `422 Unprocessable Entity` | Validation error | FastAPI auto-returns this when types/fields are wrong |
| `500 Internal Server Error` | Server crash | Unhandled backend bug |

---

## Why FastAPI?
* **Fast to write & fast to run** — minimal boilerplate, high performance.
* **Automatic validation** — uses standard Python type hints + Pydantic.
* **Auto-generated interactive docs** — visit `/docs` (Swagger UI) to test every endpoint without installing Postman first!
* **Industry standard** — widely used for Python web backends, microservices, and AI APIs.
