---
layout: page
title: Git & GitHub Home
permalink: /git/
nav_order: 1
---

# Git & GitHub (Concept-First Guide)

**Git** is a distributed version control system that tracks every change to your code locally (even offline!). **GitHub** is the cloud platform where teams store Git repositories, review Pull Requests, and run automated checks.

## Learning Roadmap

| Step | Topic | What You'll Understand |
|:-----|:------|:-----------------------|
| **1** | [How Git Works]({{ '/git/how-git-works/' | relative_url }}) | The 4 Areas mental model (`Working → Staging → Local → Remote`) |
| **2** | [Daily Workflow]({{ '/git/daily-workflow/' | relative_url }}) | `init`, `clone`, `status`, `add`, `commit`, `diff`, `.gitignore` |
| **3** | [Branches & Merging]({{ '/git/branches-and-merging/' | relative_url }}) | Why branches are cheap pointers, Fast-Forward vs Merge & conflicts |
| **4** | [GitHub & Pull Requests]({{ '/git/github-prs-and-collaboration/' | relative_url }}) | `push`, `fetch` vs `pull`, PR reviews & team workflow |
| **5** | [Undoing Mistakes Safely]({{ '/git/undoing-mistakes-safely/' | relative_url }}) | `restore`, `reset` modes, `revert` (safe!) & `stash` |

## One-Time Setup

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git config --global init.defaultBranch main
git config --list
```
