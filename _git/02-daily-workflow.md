---
layout: page
title: Daily Workflow
permalink: /git/daily-workflow/
nav_order: 3
---

# Daily Git Workflow

## Start or Clone a Repo

```bash
# New local project
mkdir my-app && cd my-app
git init

# Existing project from GitHub
git clone https://github.com/username/repo.git
```

## The Core Loop (You'll Run This 20× a Day)

```bash
git status                              # Check what changed & what's staged
git diff                                # Inspect unstaged line-by-line edits
git add app.py                          # Stage one file (or `git add .` for all)
git diff --staged                       # Review exactly what will be committed
git commit -m "feat: add jobs search"   # Save permanent snapshot locally
git log --oneline -n 10                 # View recent history
```

## Always Create `.gitignore` First!

Never commit secrets, virtual environments, or installed dependencies:

```text
.env
.venv/
__pycache__/
node_modules/
dist/
.DS_Store
```

## Good vs Bad Commit Messages

| ❌ Bad | ✅ Good |
|:-------|:--------|
| `update` | `fix: return 409 on duplicate job application` |
| `final final v2` | `feat: add debounced search filter to JobsPage` |
| `changes` | `docs: add SQL-to-ORM cheat sheet` |
