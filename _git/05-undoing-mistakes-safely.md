---
layout: page
title: Undoing Mistakes Safely
permalink: /git/undoing-mistakes-safely/
nav_order: 6
---

# Undoing Mistakes Safely in Git

Pick the right undo tool based on **whether the mistake is already pushed to GitHub**:

| Situation | Safe Command | What It Does |
|:----------|:-------------|:-------------|
| Unsaved edit in working dir | `git restore main.py` | Discards local edits in `main.py` |
| Staged wrong file (`git add`) | `git restore --staged main.py` | Unstages file, **keeps** your edits |
| Need to switch branch mid-work | `git stash` / `git stash pop` | Shelves uncommitted work temporarily |
| Bad commit **NOT pushed yet** | `git reset --soft HEAD~1` | Undoes commit, **keeps** changes staged |
| Bad commit **ALREADY pushed** | `git revert <commit-sha>` | Creates a **new** undo commit (safe for teams!) |

## `git reset` Modes Compared

| Mode | Commit History | Staging Area | Working Files |
|:-----|:---------------|:-------------|:--------------|
| `--soft` | Undone | **Kept** | **Kept** |
| `--mixed` *(default)* | Undone | Cleared | **Kept** |
| `--hard` ⚠️ | Undone | **Wiped** | **Wiped** (cannot easily recover!) |

Warning
{: .label .label-red }
**Golden Rule:** **Never** run `git reset --hard` or `git push --force` on a shared branch like `main` — it rewrites history and breaks your teammates' repos! Use **`git revert`** instead.
