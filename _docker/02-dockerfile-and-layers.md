---
layout: page
title: Dockerfile & Layers
permalink: /docker/dockerfile-and-layers/
nav_order: 3
---

# Dockerfiles, Image Layers & Build Caching

![Docker image cached layers stack and Docker Compose bridge network diagram with LPM watermark]({{ '/assets/images/docker-layers-compose.svg' | relative_url }})

Every instruction (`FROM`, `COPY`, `RUN`) creates a **cached read-only layer**. If a layer didn't change since your last build, Docker **reuses the cache** instead of re-running it!

## Why Order Matters (10× Faster Builds!)

```dockerfile
# FastAPI Dockerfile (GOOD ordering!)
FROM python:3.12-slim

WORKDIR /app

# 1. Copy & install dependencies FIRST (changes rarely -> CACHED!)
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# 2. Copy your code LAST (changes often -> only this tiny layer rebuilds!)
COPY . .

EXPOSE 8000
CMD ["fastapi", "run", "app/main.py", "--host", "0.0.0.0", "--port", "8000"]
```

If you put `COPY . .` *before* `RUN pip install`, changing **one single typo** in `main.py` would force Docker to reinstall every Python package from scratch!

## Always Add `.dockerignore`

Prevents junk files and secrets from bloating your image or leaking inside it:

```text
.venv/
__pycache__/
node_modules/
dist/
.git/
.env
```

## Multi-Stage Builds (Tiny React Production Images!)

Use **Node.js** only to compile React (`dist/`), then throw Node away and serve the tiny static files with **Nginx** (~25 MB instead of 1 GB!):

```dockerfile
FROM node:22-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM nginx:alpine
COPY --from=build /app/dist /usr/share/nginx/html
```
