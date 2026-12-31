---
layout: page
title: Final Assignment
permalink: /final-assignment/
nav_order: 30
---

# Python Final Assignment: Pro Console Contact Manager

Put **everything** you learned in Python together — **OOP, dataclasses, modules, exception handling, type annotations, file handling (JSON & CSV), and clean menu design** — into one portfolio-ready CLI application!

---

## Project Goal

Build a persistent, modular **Personal Contact Manager** that **remembers contacts even after you close and reopen the program**.

### Required Contact Fields
* `id` (auto-incremented integer)
* `name` (non-empty string)
* `phone` (**unique**, 10 digits)
* `email` (**unique**, case-insensitive, basic format check containing `@` and `.`)
* `category` (`Family`, `Friends`, `Work`, or `Other`)
* `is_favorite` (`bool`, default `False`)
* `notes` (optional string)
* `created_at` (ISO timestamp)

---

## Required Menu Features (Core MVP)

```text
=== LPM Contact Manager ===
1) Add contact
2) List all contacts (sorted alphabetically, favorites first)
3) Search contacts (by name, phone, email, or category)
4) Update contact details
5) Toggle favorite status (★)
6) Delete contact (by ID or phone, ask confirmation y/n)
7) Export contacts to CSV
8) Show summary stats (total, favorites, count per category)
9) Quit
```

---

## Sample Output

```text
Loaded 2 contacts from contacts.json.

=== LPM Contact Manager ===
1) Add contact
2) List all contacts (sorted alphabetically, favorites first)
3) Search contacts (by name, phone, email, or category)
4) Update contact details
5) Toggle favorite status (★)
6) Delete contact (by ID or phone, ask confirmation y/n)
7) Export contacts to CSV
8) Show summary stats (total, favorites, count per category)
9) Quit
Choose an option: 1
Name: Meera Nair
Phone (10 digits): 9876543210
Email: meera.nair@example.com
Category (Family/Friends/Work/Other): Work
Notes (optional): Backend mentor
Added contact #3: Meera Nair! (Saved to contacts.json)

Choose an option: 2
[★] #1 | Anu Menon  | 9811122233 | anu@example.com        | Family
    #3 | Meera Nair | 9876543210 | meera.nair@example.com | Work
    #2 | Rahul Das  | 9844455566 | rahul@example.com      | Friends

Choose an option: 3
Search query: work
Found 1 matching contact:
    #3 | Meera Nair | 9876543210 | meera.nair@example.com | Work

Choose an option: 7
Exported 3 contacts to contacts_export.csv!

Choose an option: 8
Total contacts : 3
Favorites      : 1
By category    : Family (1), Friends (1), Work (1), Other (0)

Choose an option: 9
Saved! Goodbye.
```

---

## Recommended Modular Structure

Split your code across multiple modules instead of one giant file:

```text
contact-manager/
├── main.py             # Console menu loop & user input only
├── models.py           # Contact dataclass + validation methods
├── exceptions.py       # DuplicateContactError, ContactNotFoundError, ValidationError
├── storage.py          # load_contacts() / save_contacts() using JSON + CSV export
├── manager.py          # ContactManager class (CRUD, search, stats — no input/print!)
├── contacts.json       # Auto-created data file (persists between runs)
└── README.md           # Setup & usage instructions
```

---

## Rules & Edge Cases to Handle
1. **No duplicates:** Reject adding/updating a contact if another contact already uses the same `phone` or `email` (raise `DuplicateContactError`).
2. **Graceful error handling:** Invalid menu numbers, malformed JSON file, non-digit phone numbers, or missing contact IDs must print clear messages — **never crash with a raw traceback**.
3. **Persistence:** Automatically save to `contacts.json` after every add, update, favorite toggle, or delete; load automatically when the app starts.
4. **Separation of concerns:** Keep `ContactManager` free of `input()` and `print()` so it can be reused later in a **FastAPI** web app or tested with `pytest`!
5. **Type annotations:** Add proper Python type hints (`str`, `int`, `list[Contact]`, `Contact | None`) to all functions and methods.

---

## Bonus Stretch Challenges (Stand Out!)
* **Undo last delete:** Keep a stack/variable storing the most recently deleted contact so users can restore it.
* **Backup & Restore:** Option to create a timestamped backup (`backups/contacts_2026-12-31.json`).
* **Unit tests:** Add `test_manager.py` testing duplicate detection, search, update, delete, and stats.

---

## Self-Evaluation Rubric (100 Points)

| Criteria | Points |
|:---------|:-------|
| Modular folder structure (`models`, `manager`, `storage`, `exceptions`, `main`) | 20 |
| All 8 core menu features working smoothly | 25 |
| OOP design (dataclass/class, encapsulation, custom exceptions, no global dicts) | 20 |
| JSON persistence & CSV export working cleanly | 15 |
| Validation, edge cases & graceful `try/except` handling | 10 |
| Clean naming, type annotations & `README.md` | 10 |

*(Submit your completed folder on GitHub with a short `README.md` showing a sample run screenshot!)*
