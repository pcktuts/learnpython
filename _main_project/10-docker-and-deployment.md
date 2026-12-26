---
layout: page
title: Docker & Deploy
permalink: /main-project/docker-and-deployment/
nav_order: 14
---

# Phase 6: Docker Compose, Deployment & Resume Tips

Packaging the whole stack (**PostgreSQL + FastAPI + Alembic + React/Nginx**) in Docker lets anyone run your project with **one command**.

## 1. `backend/Dockerfile`

```dockerfile
FROM python:3.12-slim

WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 8000
CMD ["sh", "-c", "alembic upgrade head && fastapi run app/main.py --host 0.0.0.0 --port 8000"]
```

## 2. `frontend/Dockerfile` (Multi-Stage Production Build)

```dockerfile
FROM node:22-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
ARG VITE_API_URL=http://localhost:8000
ENV VITE_API_URL=$VITE_API_URL
RUN npm run build

FROM nginx:alpine
COPY --from=build /app/dist /usr/share/nginx/html
COPY nginx.conf /etc/nginx/conf.d/default.conf
EXPOSE 80
```

`frontend/nginx.conf` (needed so React Router URLs like `/jobs/1` don't return 404 on refresh!):

```nginx
server {
    listen 80;
    root /usr/share/nginx/html;
    index index.html;

    location / {
        try_files $uri /index.html;
    }
}
```

## 3. Root `docker-compose.yml`

```yaml
services:
  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgrespassword
      POSTGRES_DB: hiretrack_db
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres -d hiretrack_db"]
      interval: 5s
      timeout: 5s
      retries: 5

  backend:
    build: ./backend
    environment:
      DATABASE_URL: postgresql+psycopg://postgres:postgrespassword@db:5432/hiretrack_db
      SECRET_KEY: change-this-in-production-to-a-long-random-string
      ALLOWED_ORIGINS: http://localhost:3000
    ports:
      - "8000:8000"
    depends_on:
      db:
        condition: service_healthy

  frontend:
    build:
      context: ./frontend
      args:
        VITE_API_URL: http://localhost:8000
    ports:
      - "3000:80"
    depends_on:
      - backend

volumes:
  pgdata:
```

## 4. Run the Entire Full-Stack App

```bash
docker compose up --build
```

* **Frontend:** http://localhost:3000
* **API Docs:** http://localhost:8000/docs

Stop everything cleanly:

```bash
docker compose down
```

---

## How to List HireTrack on Your Resume

> **HireTrack — Full-Stack Job Board & Applicant Tracking System** (`FastAPI`, `PostgreSQL`, `SQLAlchemy 2.0`, `Alembic`, `React`, `Tailwind CSS`, `Docker`)
> * Designed a normalized PostgreSQL schema with composite indexes, `UNIQUE` duplicate-application guards, and versioned **Alembic** migrations.
> * Built a role-based REST API (`candidate` / `recruiter`) with **Argon2** hashing, **JWT access/refresh** tokens, validated status transitions, and allowlisted multi-filter search + pagination.
> * Developed a responsive **React + Tailwind CSS** SPA with URL-synced search/filters (`useSearchParams`), role dashboards, **pytest** integration tests, and **Docker Compose** deployment.
