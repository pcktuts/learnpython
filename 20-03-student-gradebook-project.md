---
layout: page
title: "Mini Project: Student Gradebook"
permalink: /functions-gradebook-project/
nav_order: 3
parent: Functions
---

# Mini Project: Console Student Gradebook (Using Functions)

Build a menu-driven **Student Gradebook** that stores each student's marks, computes averages & letter grades, displays report cards, and finds the class topper.

---

## Requirements

Store students in a dictionary mapping **name → list of marks**:

```python
{"Anu": [88, 92, 79], "Rahul": [95, 90, 93]}
```

### Menu Options
1. **Add student** (prevent duplicate names, case-insensitive check).
2. **Add marks** for a student (accept numbers from `0` to `100` only).
3. **View report card** for all students (name, marks, average, grade).
4. **Show class topper** (highest average).
5. **Quit**.

### Grading Rules
* `90–100` → **`A+`**
* `80–89` → **`A`**
* `70–79` → **`B`**
* `60–69` → **`C`**
* `50–59` → **`D`**
* Below `50` → **`F`**

### Suggested Functions

| Function | Responsibility |
|:---------|:---------------|
| `show_menu()` | Prints the menu options |
| `add_student(students)` | Adds a new student with an empty marks list |
| `add_marks(students)` | Validates and appends marks (`0–100`) |
| `calculate_average(marks)` | Returns average score (or `0.0` if empty) |
| `get_grade(average)` | Returns letter grade string |
| `view_report_cards(students)` | Displays every student's marks, average & grade |
| `show_topper(students)` | Finds and prints the student with highest average |
| `main()` | Runs the menu loop |

---

## Sample Output

```text
=== Student Gradebook ===
1) Add student
2) Add marks
3) View report cards
4) Show topper
5) Quit
Choose an option: 1
Student name: Anu
Added student 'Anu'!

Choose an option: 1
Student name: Rahul
Added student 'Rahul'!

Choose an option: 2
Student name: Anu
Enter mark (0-100): 88
Added 88.0 to Anu's marks.

Choose an option: 2
Student name: Anu
Enter mark (0-100): 92
Added 92.0 to Anu's marks.

Choose an option: 2
Student name: Rahul
Enter mark (0-100): 95
Added 95.0 to Rahul's marks.

Choose an option: 3
Anu | Marks: [88.0, 92.0] | Avg: 90.00 | Grade: A+
Rahul | Marks: [95.0] | Avg: 95.00 | Grade: A+

Choose an option: 4
Class Topper: Rahul (Avg: 95.00, Grade: A+)

Choose an option: 5
Goodbye!
```

---

## Solution

Try building it in `gradebook.py` first before clicking **Show Solution**!

<details markdown="1">
<summary>Show Solution</summary>

```python
def show_menu():
    print("\n=== Student Gradebook ===")
    print("1) Add student")
    print("2) Add marks")
    print("3) View report cards")
    print("4) Show topper")
    print("5) Quit")


def find_student_key(students, name):
    target = name.strip().lower()
    for key in students:
        if key.lower() == target:
            return key
    return None


def add_student(students):
    name = input("Student name: ").strip()
    if not name:
        print("Name cannot be empty.")
        return

    if find_student_key(students, name):
        print(f"Student '{name}' already exists.")
        return

    students[name] = []
    print(f"Added student '{name}'!")


def add_marks(students):
    name = input("Student name: ").strip()
    key = find_student_key(students, name)
    if not key:
        print("Student not found. Add the student first.")
        return

    try:
        mark = float(input("Enter mark (0-100): "))
    except ValueError:
        print("Invalid mark. Please enter a number.")
        return

    if mark < 0 or mark > 100:
        print("Mark must be between 0 and 100.")
        return

    students[key].append(mark)
    print(f"Added {mark} to {key}'s marks.")


def calculate_average(marks):
    if not marks:
        return 0.0
    return sum(marks) / len(marks)


def get_grade(average):
    if average >= 90:
        return "A+"
    if average >= 80:
        return "A"
    if average >= 70:
        return "B"
    if average >= 60:
        return "C"
    if average >= 50:
        return "D"
    return "F"


def view_report_cards(students):
    if not students:
        print("No students yet.")
        return

    for name, marks in students.items():
        if not marks:
            print(f"{name} | Marks: [] | No marks added yet")
            continue
        avg = calculate_average(marks)
        grade = get_grade(avg)
        print(f"{name} | Marks: {marks} | Avg: {avg:.2f} | Grade: {grade}")


def show_topper(students):
    top_name = None
    top_avg = -1.0

    for name, marks in students.items():
        if not marks:
            continue
        avg = calculate_average(marks)
        if avg > top_avg:
            top_avg = avg
            top_name = name

    if top_name is None:
        print("No marks recorded yet.")
        return

    print(f"Class Topper: {top_name} (Avg: {top_avg:.2f}, Grade: {get_grade(top_avg)})")


def main():
    students = {}

    while True:
        show_menu()
        choice = input("Choose an option: ").strip()

        if choice == "1":
            add_student(students)
        elif choice == "2":
            add_marks(students)
        elif choice == "3":
            view_report_cards(students)
        elif choice == "4":
            show_topper(students)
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
python gradebook.py
```

</details>

---

## Bonus Challenges
1. Add a **Search student** option that shows one student's report card.
2. Add **Remove student** by name.
3. Show the **class average** across all students with recorded marks.
