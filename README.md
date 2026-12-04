# Hangman Game 🎄

A Python Hangman game presented in a Jupyter Notebook. The secret words are English words related to Christmas.

## How to play

- The game selects a word at random from a list of 10 words.
- Guess one letter at a time. Correct guesses reveal every matching position in the word.
- You begin with 6 lives. An incorrect guess uses one life and updates the text drawing of the hangman.
- The game rejects input that is not one alphabetic character and rejects letters already guessed.
- You win by revealing all the letters before your lives run out. If you lose, the game displays the secret word.

## Run the game

1. Open `hangman_miniproject.ipynb` in Jupyter Notebook, JupyterLab, or another notebook environment with a Python kernel.
2. Use Python 3.12 or newer. The notebook contains an f-string syntax that requires Python 3.12 or newer.
3. Run the cells that import `random`, define the word list, and define the game functions, in order.
4. Skip the example/test cells that call game functions. Some print a hangman stage; others prompt for guesses or start a round. After the function definitions, run one cell that calls `demo_hangman()` to play.

The notebook uses Python's built-in `random` module and does not import third-party Python packages.

## Project files

- `hangman_miniproject.ipynb` — the game code and interactive example runs.
- `hangman_presentation.pdf` — the project presentation.
- `README.md` — this overview and the instructions above.

## Python concepts in the project

The notebook uses functions, a list of possible words, a set of tried letters, loops, conditionals, input validation, and a dictionary to keep track of the game state.
