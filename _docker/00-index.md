---
layout: page
title: Docker Home
permalink: /docker/
nav_order: 1
---

# Docker (Concept-First Guide)

Every developer has heard: *"It works on my machine!"* **Docker** solves that permanently by packaging your **app + exact runtime + dependencies** into one lightweight, portable **container** that runs identically on Windows, macOS, Linux, and cloud servers.

## Learning Roadmap

| Step | Topic | What You'll Understand |
|:-----|:------|:-----------------------|
| **1** | [Containers vs VMs & Images]({{ '/docker/containers-vs-vms/' | relative_url }}) | Why containers are fast/small + `Dockerfile → Image → Container` |
| **2** | [Dockerfile & Layers]({{ '/docker/dockerfile-and-layers/' | relative_url }}) | Layer caching, `.dockerignore` & multi-stage React builds |
| **3** | [Essential Commands]({{ '/docker/essential-commands/' | relative_url }}) | Daily `build`, `run`, `ps`, `logs`, `exec`, `stop`, `rm` cheat sheet |
| **4** | [Volumes & Networking]({{ '/docker/volumes-and-networking/' | relative_url }}) | Keeping PostgreSQL data safe, `-p` port mapping & `db:5432` DNS |
| **5** | [Docker Compose Full-Stack]({{ '/docker/docker-compose-fullstack/' | relative_url }}) | Running **React + FastAPI + PostgreSQL** with one command! |

## Verify Docker Installation

```bash
docker --version
docker compose version
docker run --rm hello-world
```
