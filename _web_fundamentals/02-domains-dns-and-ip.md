---
layout: page
title: Domains, DNS & IP Addresses
permalink: /web-fundamentals/domains-dns-and-ip/
nav_order: 3
---

# How Domains, DNS & IP Addresses Work

Every computer connected to a network has a numeric address called an **IP address** (like `203.0.113.42` for IPv4 or `2001:db8::1` for IPv6). Because humans can't memorize numbers for every website, we use **domain names** (`hiretrack.app`, `google.com`).

## DNS = The Internet's Phonebook

**DNS** (Domain Name System) translates human-readable domain names into IP addresses:

![How Domains, DNS and IP Addresses work with LPM watermark]({{ '/assets/images/web-domains-dns.svg' | relative_url }})

## Anatomy of a URL

```text
https://api.hiretrack.app:443/jobs?search=python#top
└─┬──┘  └┬─┘└─────┬─────┘ └┬┘ └─┬─┘└─────┬──────┘└┬─┘
scheme  sub   root domain port path    query   fragment
```

* **Registrar:** Where you buy a domain (e.g., Namecheap, Cloudflare Registrar, GoDaddy).
* **DNS Host:** Where you manage its records (often Cloudflare or your registrar).

## Common DNS Records You Must Know

| Record Type | Purpose | Example |
|:------------|:--------|:--------|
| **`A`** | Points domain to an **IPv4** address | `hiretrack.app` → `203.0.113.42` |
| **`AAAA`** | Points domain to an **IPv6** address | `hiretrack.app` → `2001:db8::1` |
| **`CNAME`** | Alias pointing one domain to another domain | `www.hiretrack.app` → `hiretrack.app` or `frontend.vercel.app` |
| **`MX`** | Mail servers for receiving email | `@` → mail provider |
| **`TXT`** | Verification & email security (SPF/DKIM) | Domain ownership checks |

* **TTL (Time To Live):** How many seconds DNS answers are cached (e.g., `300` = 5 minutes). That's why DNS changes aren't always instant ("DNS propagation").

---

## Special Local Addresses (Interview Classic!)

| Address | Meaning |
|:--------|:--------|
| **`127.0.0.1` (`localhost`)** | *This exact machine only* — cannot be reached from another phone/computer |
| **`0.0.0.0`** | Listen on **all** network interfaces (required inside **Docker containers** so port mapping works!) |

## Test DNS Locally

```bash
nslookup google.com
```
