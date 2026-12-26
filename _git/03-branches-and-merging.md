---
layout: page
title: Branches & Merging
permalink: /git/branches-and-merging/
nav_order: 4
---

# Branches, Merging & Conflict Resolution

![Git branches and merging commit graph diagram showing feature/login branching from main and merging back via Pull Request with LPM watermark]({{ '/assets/images/git-branching-merging.svg' | relative_url }})

## Key Concept: A Branch Is Just a Pointer
A branch does **not** duplicate your project folder! It is a tiny file storing the 40-character SHA of one commit. **`HEAD`** simply tells Git which branch you are currently standing on.

## Everyday Branch Commands

```bash
git branch                          # List local branches
git switch -c feature/login         # Create AND switch to a new branch
git switch main                     # Switch back to main
git merge feature/login             # Merge feature/login into current branch (main)
git branch -d feature/login         # Delete branch after merging
```

## Two Types of Merge
* **Fast-Forward Merge:** `main` hasn't moved since you branched — Git just slides the `main` pointer forward cleanly.
* **Merge Commit:** Both `main` and `feature/login` have new commits — Git creates a new commit (`M1`) joining both histories.

## Resolving a Merge Conflict (Don't Panic!)

A conflict simply means **both branches edited the same lines** and Git wants a human to choose:

```text
<<<<<<< HEAD
title = "HireTrack Job Board"
=======
title = "HireTrack Careers Platform"
>>>>>>> feature/rename
```

1. Open the file, keep the exact code you want, and **delete all 3 marker lines** (`<<<<<<<`, `=======`, `>>>>>>>`).
2. Save the file, then:
   ```bash
   git add app.py
   git commit -m "merge: resolve title conflict"
   ```
