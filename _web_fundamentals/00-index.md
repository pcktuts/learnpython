---
layout: page
title: Overview
permalink: /web-fundamentals/
nav_order: 1
---

# Web, Networking & Deployment Fundamentals

Knowing how to write Python and React is only **half** of being a backend/full-stack engineer. To ship real products — and crush technical interviews — you also need to understand **what actually happens on the internet** between typing a URL and seeing data from PostgreSQL.

## Learning Roadmap

| Step | Topic | Key Questions Answered |
|:-----|:------|:-----------------------|
| **1** | [Request–Response Lifecycle]({{ '/web-fundamentals/request-response-lifecycle/' | relative_url }}) | What happens step by step when a user visits `https://hiretrack.app/jobs`? |
| **2** | [Domains, DNS & IP Addresses]({{ '/web-fundamentals/domains-dns-and-ip/' | relative_url }}) | How does a domain name find your server? What are `A`, `CNAME`, `localhost` & `0.0.0.0`? |
| **3** | [Ports, HTTP & HTTPS]({{ '/web-fundamentals/ports-protocols-and-https/' | relative_url }}) | What is a port number? Why `:5173`, `:8000`, `:5432`, `:80`, `:443`? How does HTTPS work? |
| **4** | [Reverse Proxy, Nginx & CORS]({{ '/web-fundamentals/reverse-proxy-and-cors/' | relative_url }}) | Why put Nginx in front of FastAPI? How does one domain serve both React and FastAPI? |
| **5** | [Environments, Secrets & Logs]({{ '/web-fundamentals/environments-and-secrets/' | relative_url }}) | How do `dev`, `staging`, and `prod` differ? How should secrets & health checks work? |
| **6** | [Deploying Frontend & Backend]({{ '/web-fundamentals/deploying-frontend-and-backend/' | relative_url }}) | How do I actually deploy React + FastAPI + PostgreSQL live with a custom domain? |
| **7** | [Production Checklist & Q&A]({{ '/web-fundamentals/production-checklist/' | relative_url }}) | What should I verify before launch, and what do interviewers ask? |

> **Tip:** Every concept here connects directly to your **HireTrack** capstone project (`React + FastAPI + PostgreSQL`).
