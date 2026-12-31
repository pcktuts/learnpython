---
layout: page
title: "Mini Project: Quiz Game"
permalink: /functions-quiz-project/
nav_order: 4
parent: Functions
---

# Mini Project: Console Quiz Game (Using Functions)

Build an interactive **Multiple-Choice Quiz Game** with input validation, instant feedback, final percentage score, and replay support — cleanly organized into small functions.

---

## Requirements

Store questions as a **list of dictionaries**:

```python
{
    "question": "Which keyword defines a function in Python?",
    "options": {"A": "func", "B": "def", "C": "function", "D": "lambda"},
    "answer": "B",
}
```

### Features
1. Loop through at least **5 Python questions**.
2. Reject invalid choices (only accept `A`, `B`, `C`, or `D`, case-insensitive).
3. Tell the user `"Correct!"` or show the right answer immediately.
4. Show final score, percentage, and a friendly performance message.
5. Ask `"Play again? (y/n): "` and restart cleanly if the user types `y`.

### Suggested Functions

| Function | Responsibility |
|:---------|:---------------|
| `get_questions()` | Returns the list of quiz question dictionaries |
| `ask_question(item, number, total)` | Displays one question, validates input, returns `True`/`False` |
| `get_feedback(score, total)` | Returns a message based on percentage score |
| `show_result(score, total)` | Prints final score, percentage & feedback |
| `play_quiz()` | Runs one complete round of the quiz |
| `main()` | Handles the replay loop |

---

## Sample Output

```text
=== Welcome to the LPM Python Quiz ===

Question 1 of 5: Which keyword defines a function in Python?
  A) func
  B) def
  C) function
  D) define
Your answer (A/B/C/D): b
Correct!

Question 2 of 5: Which data type is immutable?
  A) list
  B) dict
  C) set
  D) tuple
Your answer (A/B/C/D): d
Correct!

Question 3 of 5: What does len('hello') return?
  A) 4
  B) 5
  C) 6
  D) Error
Your answer (A/B/C/D): b
Correct!

Question 4 of 5: Which method adds an item to the end of a list?
  A) append()
  B) add()
  C) push()
  D) insert()
Your answer (A/B/C/D): a
Correct!

Question 5 of 5: What keyword exits a loop immediately?
  A) stop
  B) exit
  C) break
  D) continue
Your answer (A/B/C/D): a
Wrong! The correct answer is C) break

=== Final Result ===
Score: 4 / 5 (80.0%)
Great job! You know your Python basics well.

Play again? (y/n): n
Thanks for playing!
```

---

## Solution

Try writing it in `quiz_game.py` first before clicking **Show Solution**!

<details markdown="1">
<summary>Show Solution</summary>

```python
def get_questions():
    return [
        {
            "question": "Which keyword defines a function in Python?",
            "options": {"A": "func", "B": "def", "C": "function", "D": "define"},
            "answer": "B",
        },
        {
            "question": "Which data type is immutable?",
            "options": {"A": "list", "B": "dict", "C": "set", "D": "tuple"},
            "answer": "D",
        },
        {
            "question": "What does len('hello') return?",
            "options": {"A": "4", "B": "5", "C": "6", "D": "Error"},
            "answer": "B",
        },
        {
            "question": "Which method adds an item to the end of a list?",
            "options": {"A": "append()", "B": "add()", "C": "push()", "D": "insert()"},
            "answer": "A",
        },
        {
            "question": "What keyword exits a loop immediately?",
            "options": {"A": "stop", "B": "exit", "C": "break", "D": "continue"},
            "answer": "C",
        },
    ]


def ask_question(item, number, total):
    print(f"\nQuestion {number} of {total}: {item['question']}")
    for key, text in item["options"].items():
        print(f"  {key}) {text}")

    while True:
        choice = input("Your answer (A/B/C/D): ").strip().upper()
        if choice in item["options"]:
            break
        print("Invalid input. Please enter A, B, C, or D.")

    if choice == item["answer"]:
        print("Correct!")
        return True

    correct_key = item["answer"]
    print(f"Wrong! The correct answer is {correct_key}) {item['options'][correct_key]}")
    return False


def get_feedback(score, total):
    percent = (score / total) * 100
    if percent == 100:
        return "Perfect score! Amazing work!"
    if percent >= 80:
        return "Great job! You know your Python basics well."
    if percent >= 50:
        return "Good effort! Review the lessons and try again."
    return "Keep practicing — you'll get there!"


def show_result(score, total):
    percent = (score / total) * 100
    print("\n=== Final Result ===")
    print(f"Score: {score} / {total} ({percent:.1f}%)")
    print(get_feedback(score, total))


def play_quiz():
    questions = get_questions()
    score = 0
    total = len(questions)

    for index, item in enumerate(questions, start=1):
        if ask_question(item, index, total):
            score += 1

    show_result(score, total)


def main():
    print("=== Welcome to the LPM Python Quiz ===")
    while True:
        play_quiz()
        again = input("\nPlay again? (y/n): ").strip().lower()
        if again != "y":
            print("Thanks for playing!")
            break


if __name__ == "__main__":
    main()
```

### Run It Locally

```bash
python quiz_game.py
```

</details>

---

## Bonus Challenges
1. Use Python's `random.shuffle()` to randomize the question order on each round.
2. Add a **Review wrong answers** summary at the end of the quiz.
3. Track and display the **high score** across multiple rounds in the same session.
