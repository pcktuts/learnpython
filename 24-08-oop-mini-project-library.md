---
layout: page
title: "Mini Project: Library Manager"
permalink: /oop-library-project/
nav_order: 8
parent: Object Oriented Programming
---

# OOP Mini Project 2: Library Management System

Practice **`@dataclass`**, **Dunder methods (`__str__`)**, **Object State**, and **Composition** by modeling books, members, and borrowing rules cleanly.

## OOP Concepts You Will Use
* **`@dataclass`:** Clean model definitions for `Book` and `Member`.
* **Encapsulation of rules:** `Library` coordinates borrowing limits (max 2 books per member) and prevents borrowing an already checked-out book.
* **Clean object relationships:** `Member` stores borrowed book IDs; `Library` owns the catalog and member registry.

## Requirements
1. Add books (`book_id`, `title`, `author`) and register members (`member_id`, `name`).
2. Search books by keyword (title or author, case-insensitive).
3. Borrow a book (block if unavailable or member already holds **2 books**).
4. Return a book cleanly (block if member didn't borrow it).
5. Display catalog availability status (`Available` / `Borrowed`).

---

## Sample Output

```text
Diya Thomas borrowed 'Python Crash Course'.
Diya Thomas borrowed 'Clean Code'.

=== LPM Community Library Catalog ===
  [B1] Python Crash Course by Eric Matthes (Borrowed)
  [B2] Clean Code by Robert Martin (Borrowed)
  [B3] Designing Data-Intensive Apps by Martin Kleppmann (Available)
Diya Thomas returned 'Python Crash Course'.

Search 'clean': ['[B2] Clean Code by Robert Martin (Borrowed)']

=== LPM Community Library Catalog ===
  [B1] Python Crash Course by Eric Matthes (Available)
  [B2] Clean Code by Robert Martin (Borrowed)
  [B3] Designing Data-Intensive Apps by Martin Kleppmann (Available)
```

---

## Solution

Try building `library_app.py` yourself first before clicking **Show Solution**!

<details markdown="1">
<summary>Show Solution</summary>

```python
from dataclasses import dataclass, field


@dataclass
class Book:
    book_id: str
    title: str
    author: str
    is_available: bool = True

    def __str__(self) -> str:
        status = "Available" if self.is_available else "Borrowed"
        return f"[{self.book_id}] {self.title} by {self.author} ({status})"


@dataclass
class Member:
    member_id: str
    name: str
    borrowed_ids: list[str] = field(default_factory=list)
    max_books: int = 2

    def can_borrow(self) -> bool:
        return len(self.borrowed_ids) < self.max_books

    def __str__(self) -> str:
        return f"{self.member_id} - {self.name} (Borrowed: {len(self.borrowed_ids)}/{self.max_books})"


class Library:
    def __init__(self, name: str):
        self.name = name
        self._books: dict[str, Book] = {}
        self._members: dict[str, Member] = {}

    def add_book(self, book: Book) -> None:
        if book.book_id in self._books:
            raise ValueError(f"Book ID '{book.book_id}' already exists.")
        self._books[book.book_id] = book

    def register_member(self, member: Member) -> None:
        if member.member_id in self._members:
            raise ValueError(f"Member ID '{member.member_id}' already exists.")
        self._members[member.member_id] = member

    def search_books(self, keyword: str) -> list[Book]:
        term = keyword.strip().lower()
        return [
            b for b in self._books.values()
            if term in b.title.lower() or term in b.author.lower()
        ]

    def borrow_book(self, member_id: str, book_id: str) -> None:
        member = self._members.get(member_id)
        book = self._books.get(book_id)
        if not member:
            raise ValueError("Member not found.")
        if not book:
            raise ValueError("Book not found.")
        if not book.is_available:
            raise ValueError(f"'{book.title}' is already borrowed.")
        if not member.can_borrow():
            raise ValueError(f"{member.name} has reached the max limit of {member.max_books} books.")

        book.is_available = False
        member.borrowed_ids.append(book.book_id)
        print(f"{member.name} borrowed '{book.title}'.")

    def return_book(self, member_id: str, book_id: str) -> None:
        member = self._members.get(member_id)
        book = self._books.get(book_id)
        if not member or not book:
            raise ValueError("Invalid member or book ID.")
        if book_id not in member.borrowed_ids:
            raise ValueError(f"{member.name} did not borrow '{book.title}'.")

        book.is_available = True
        member.borrowed_ids.remove(book_id)
        print(f"{member.name} returned '{book.title}'.")

    def show_catalog(self) -> None:
        print(f"\n=== {self.name} Catalog ===")
        for book in self._books.values():
            print(f"  {book}")


if __name__ == "__main__":
    lib = Library("LPM Community Library")
    lib.add_book(Book("B1", "Python Crash Course", "Eric Matthes"))
    lib.add_book(Book("B2", "Clean Code", "Robert Martin"))
    lib.add_book(Book("B3", "Designing Data-Intensive Apps", "Martin Kleppmann"))

    lib.register_member(Member("M1", "Diya Thomas"))

    lib.borrow_book("M1", "B1")
    lib.borrow_book("M1", "B2")
    lib.show_catalog()

    lib.return_book("M1", "B1")
    print("\nSearch 'clean':", [str(b) for b in lib.search_books("clean")])
    lib.show_catalog()
```

### Run It Locally

```bash
python library_app.py
```

</details>
