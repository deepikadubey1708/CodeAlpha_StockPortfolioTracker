# Hangman Game

A text-based Hangman game written in Python, built as **CodeAlpha Task 1**.

Guess the hidden word one letter at a time. You lose after 6 wrong guesses.

## Features

- Random word chosen from a list of 5 words
- Progress shown with underscores for unguessed letters
- Displays remaining wrong guesses and letters already guessed
- Input validation (single letters only, repeated guesses don't cost a turn)
- Upper and lower case input both accepted
- Option to play again

## Requirements

- Python 3.6 or later
- No external libraries (uses only the built-in `random` module)

## How to Run

1. Clone or download this repository.
2. Open a terminal in the project folder.
3. Run:

```bash
python hangman.py
```

On some systems, use `python3 hangman.py`.

## Sample Gameplay

```text
=== HANGMAN ===
Guess the word one letter at a time. You get 6 wrong guesses.

Word: _ _ _ _ _ _
Wrong guesses left: 6
Letters guessed: none
Guess a letter: p
Good guess

Word: p _ _ _ _ _
Wrong guesses left: 6
Letters guessed: p
Guess a letter: z
Wrong guess
```

## Concepts Used

- `random.choice`
- `while` loops and `if-else` conditions
- Functions
- Strings, lists and sets

## Customization

Edit these constants at the top of the script:

- `WORDS`: add or change the words (use lowercase)
- `MAX_WRONG`: change the number of wrong guesses allowed
