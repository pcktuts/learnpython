---
layout: page
title: Docker Compose Full-Stack
permalink: /docker/docker-compose-fullstack/
nav_order: 6
---

# Running a Full-Stack App with Docker Compose

**Docker Compose** lets you define multiple containers (`frontend`, `backend`, `db`), their networks, volumes, healthchecks, and environment variables in **one `docker-compose.yml` file** — and start the entire system with **one command**.

```yaml
services:
  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgrespassword
      POSTGRES_DB: app_db
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres -d app_db"]
      interval: 5s
      timeout: 5s
      retries: 5

  backend:
    build: ./backend
    environment:
      # Notice host is "db" (the Compose service name!), NOT localhost
      DATABASE_URL: postgresql+psycopg://postgres:postgrespassword@db:5432/app_db
    ports:
      - "8000:8000"
    depends_on:
      db:
        condition: service_healthy   # Waits until Postgres actually accepts queries!

  frontend:
    build: ./frontend
    ports:
      - "3000:80"
    depends_on:
      - backend

volumes:
  pgdata:
```

## Everyday Compose Commands

```bash
docker compose up --build        # Build images & start all services (foreground logs)
docker compose up -d --build     # Start detached in background
docker compose ps                # Show status of all services
docker compose logs -f backend   # Follow logs for one service
docker compose exec db psql -U postgres -d app_db   # Open psql inside DB container
docker compose down              # Stop & remove containers (KEEPS pgdata volume!)
docker compose down -v           # Stop & DELETE volume (⚠️ wipes DB data!)
```

See this exact pattern applied end-to-end in [HireTrack Phase 6: Docker & Deploy]({{ '/main-project/docker-and-deployment/' | relative_url }})!
