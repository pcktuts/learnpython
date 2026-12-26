---
layout: page
title: Essential Commands
permalink: /docker/essential-commands/
nav_order: 4
---

# Essential Docker Commands Cheat Sheet

## Build & Run

```bash
# Build an image from Dockerfile in current folder
docker build -t my-fastapi-app:1.0 .

# Run container in background (-d), map host:container port (-p), give a name
docker run -d --name api -p 8000:8000 -e ENV=dev my-fastapi-app:1.0
```

## Inspect & Debug

```bash
docker ps                        # List running containers
docker ps -a                     # List ALL containers (including stopped)
docker logs -f api               # Stream live logs from container
docker exec -it api bash         # Open a shell inside a running container
docker images                    # List local images
```

## Stop & Clean Up

```bash
docker stop api                  # Stop cleanly
docker start api                 # Start again
docker rm -f api                 # Force stop & remove container
docker rmi my-fastapi-app:1.0    # Remove image
docker system prune              # Clean unused stopped containers & dangling layers
```

## Quick One-Liners for Local Dev Services

```bash
# PostgreSQL 16 (with persistent volume!)
docker run -d --name lpm-pg -p 5432:5432 \
  -e POSTGRES_PASSWORD=postgres -v lpm_pgdata:/var/lib/postgresql/data \
  postgres:16-alpine

# Redis 7
docker run -d --name lpm-redis -p 6379:6379 redis:7-alpine

# RabbitMQ 3 with Management UI (:15672)
docker run -d --name lpm-rabbit -p 5672:5672 -p 15672:15672 rabbitmq:3-management-alpine
```
