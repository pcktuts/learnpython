---
layout: page
title: How Git Works
permalink: /git/how-git-works/
nav_order: 2
---

# How Git Works — The 4 Areas Mental Model

![How Git Works 4 areas mental model diagram showing Working Directory, Staging Area, Local Repository, and Remote GitHub with LPM watermark]({{ '/assets/images/git-workflow-areas.svg' | relative_url }})

If you memorize Git commands blindly, Git feels terrifying. Once you picture **where your code lives** across these 4 boxes, every command is obvious:

| Area | Plain-English Meaning | Command Moving **Out** |
|:-----|:----------------------|:-----------------------|
| **1. Working Directory** | Regular files you edit in VS Code | `git add` |
| **2. Staging Area (Index)** | A draft box selecting *exactly* which edits belong in the next commit | `git commit` |
| **3. Local Repository (`.git/`)** | Permanent immutable commit history on **your laptop** (works offline!) | `git push` |
| **4. Remote (GitHub)** | Shared cloud copy for backup, PRs, reviews & CI/CD | `git pull` (`fetch` + `merge`) |

## Why Does Git Have a Staging Area?
Suppose you fixed a **login bug** AND started an unfinished **navbar change**. Staging lets you commit *only* the login fix cleanly (`git add auth.py && git commit -m "fix: handle expired JWT"`) while keeping your unfinished navbar edits untouched!

## What Is a Commit?
A commit is **a permanent snapshot** of your staged project (not just a file diff!), identified by a unique SHA hash (e.g., `a1b2c3d`), linked to its **parent commit** — forming a timeline graph.
