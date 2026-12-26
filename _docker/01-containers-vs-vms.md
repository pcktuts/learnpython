---
layout: page
title: Containers vs VMs & Images
permalink: /docker/containers-vs-vms/
nav_order: 2
---

# Containers vs Virtual Machines & Images

![Docker core concepts diagram comparing Virtual Machines vs Containers and Dockerfile to Image to Container with LPM watermark]({{ '/assets/images/docker-image-container-vm.svg' | relative_url }})

## Virtual Machines vs Docker Containers

| Factor | Virtual Machine (VM) | Docker Container |
|:-------|:---------------------|:-----------------|
| **OS Layer** | Full separate **Guest OS** per VM | **Shares host OS kernel** |
| **Size** | Gigabytes (GBs) | Megabytes (MBs) |
| **Boot Time** | 30 seconds – minutes | **< 1 second** |
| **Efficiency** | High RAM/CPU overhead | Near-native performance |

## The 3 Core Words (OOP Analogy)

| Docker Term | OOP Analogy | Plain-English Meaning |
|:------------|:------------|:----------------------|
| **`Dockerfile`** | Source code | Text recipe explaining how to build an image |
| **Image** | **Class** (Blueprint) | Read-only snapshot of OS libs + runtime + app (downloaded from Docker Hub) |
| **Container** | **Object** (Instance) | Live running process created from an image (you can run 1 or 10 copies!) |

Deleting a container **never** deletes its image — you can start a fresh container from the same image in milliseconds.
