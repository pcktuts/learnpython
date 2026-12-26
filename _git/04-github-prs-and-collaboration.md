---
layout: page
title: GitHub & Pull Requests
permalink: /git/github-prs-and-collaboration/
nav_order: 5
---

# GitHub Collaboration & Pull Requests (PRs)

## `fetch` vs `pull` (Common Interview Question!)
* **`git fetch`:** Downloads new commits from GitHub into `origin/main` **without** touching your local files — safe to inspect first!
* **`git pull`:** Runs **`git fetch` + `git merge`** in one step.

## The Standard Team Feature-Branch Workflow

```bash
# 1. Start fresh from latest main
git switch main
git pull origin main

# 2. Create a focused feature branch
git switch -c feature/pagination

# 3. Work, stage, commit cleanly
git add .
git commit -m "feat: add pagination metadata to GET /jobs"

# 4. Push your branch to GitHub (-u links tracking once)
git push -u origin feature/pagination
```

5. Open a **Pull Request (PR)** on GitHub targeting `main`.
6. Teammates **review the diff**, automated CI checks run (e.g., `pytest`, `npm run build`), and once approved → **Merge PR**!
7. Back locally, switch to `main`, run `git pull`, and delete the merged local branch (`git branch -d feature/pagination`).

Best practice
{: .label .label-green }
Keep PRs **small and focused** (one feature or bug fix per PR) so teammates can review them in minutes instead of hours!
