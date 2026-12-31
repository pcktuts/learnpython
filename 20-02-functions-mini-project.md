---
layout: page
title: "Mini Project: Expense Tracker"
permalink: /functions-mini-project/
nav_order: 2
parent: Functions
---

# Mini Project: Console Expense Tracker (Using Functions)

Now that you know **variables, conditionals, loops, lists, dictionaries, and functions**, let's put them all together in a small console app!

> **Goal:** Break the program into small, clean, reusable functions instead of writing everything in one giant loop.

---

## Requirements

Build a menu-driven **Expense Tracker** storing each expense as a dictionary inside a list:

```python
{"title": "Lunch", "category": "Food", "amount": 180.0}
```

### Menu Options
1. **Add expense** — ask for title, category, and amount (reject `0` or negative amounts).
2. **View all expenses** — print every expense in a neat numbered list (or `"No expenses yet."`).
3. **Show total & category summary** — display overall total spent and total per category.
4. **Filter by category** — show only expenses matching a category (case-insensitive).
5. **Quit** — exit cleanly.

### Suggested Functions to Create

| Function | Responsibility |
|:---------|:---------------|
| `show_menu()` | Prints the numbered menu |
| `add_expense(expenses)` | Gets user input, validates amount, appends dict |
| `view_expenses(expenses)` | Prints formatted list of expenses |
| `calculate_total(expenses)` | Returns total amount spent (reusable!) |
| `show_summary(expenses)` | Prints total + breakdown per category |
| `filter_by_category(expenses)` | Filters & displays matching expenses using `view_expenses()` |
| `main()` | Runs the menu loop |

---

## Sample Output

```text
=== Expense Tracker ===
1) Add expense
2) View all expenses
3) Show total & summary
4) Filter by category
5) Quit
Choose an option: 1
Title: Lunch
Category: Food
Amount (₹): 180
Added 'Lunch' (₹180.00)!

Choose an option: 1
Title: Metro
Category: Travel
Amount (₹): 60
Added 'Metro' (₹60.00)!

Choose an option: 2
1. Lunch | Food | ₹180.00
2. Metro | Travel | ₹60.00

Choose an option: 3
Total spent: ₹240.00
By category:
- Food: ₹180.00
- Travel: ₹60.00

Choose an option: 4
Enter category to filter: food
1. Lunch | Food | ₹180.00
Category total: ₹180.00

Choose an option: 5
Goodbye!
```

---

## Solution

Try building it yourself in `expense_tracker.py` first before clicking **Show Solution**!

<details markdown="1">
<summary>Show Solution</summary>

```python
def show_menu():
    print("\n=== Expense Tracker ===")
    print("1) Add expense")
    print("2) View all expenses")
    print("3) Show total & summary")
    print("4) Filter by category")
    print("5) Quit")


def add_expense(expenses):
    title = input("Title: ").strip()
    category = input("Category: ").strip()

    try:
        amount = float(input("Amount (₹): "))
    except ValueError:
        print("Invalid amount. Please enter a number.")
        return

    if not title or not category:
        print("Title and category cannot be empty.")
        return

    if amount <= 0:
        print("Amount must be greater than 0.")
        return

    expenses.append({
        "title": title,
        "category": category,
        "amount": amount,
    })
    print(f"Added '{title}' (₹{amount:.2f})!")


def view_expenses(expenses):
    if not expenses:
        print("No expenses found.")
        return

    for i, item in enumerate(expenses, start=1):
        print(f"{i}. {item['title']} | {item['category']} | ₹{item['amount']:.2f}")


def calculate_total(expenses):
    total = 0.0
    for item in expenses:
        total += item["amount"]
    return total


def show_summary(expenses):
    if not expenses:
        print("No expenses yet.")
        return

    total = calculate_total(expenses)
    print(f"Total spent: ₹{total:.2f}")

    by_category = {}
    for item in expenses:
        cat = item["category"].title()
        by_category[cat] = by_category.get(cat, 0.0) + item["amount"]

    print("By category:")
    for cat, amt in by_category.items():
        print(f"- {cat}: ₹{amt:.2f}")


def filter_by_category(expenses):
    if not expenses:
        print("No expenses yet.")
        return

    target = input("Enter category to filter: ").strip().lower()
    matches = [item for item in expenses if item["category"].lower() == target]

    if not matches:
        print(f"No expenses found in '{target}'.")
        return

    view_expenses(matches)
    print(f"Category total: ₹{calculate_total(matches):.2f}")


def main():
    expenses = []

    while True:
        show_menu()
        choice = input("Choose an option: ").strip()

        if choice == "1":
            add_expense(expenses)
        elif choice == "2":
            view_expenses(expenses)
        elif choice == "3":
            show_summary(expenses)
        elif choice == "4":
            filter_by_category(expenses)
        elif choice == "5":
            print("Goodbye!")
            break
        else:
            print("Invalid choice. Enter a number from 1 to 5.")


if __name__ == "__main__":
    main()
```

### Run It Locally

```bash
python expense_tracker.py
```

</details>

---

## Bonus Challenges
1. Add option **Delete an expense** by its list number.
2. Add a function `highest_expense(expenses)` that returns the single largest expense.
3. Add a **monthly budget limit** and print a warning whenever `calculate_total(expenses)` exceeds it.
