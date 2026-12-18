# Rock Paper Scissors Game (Python)

A simple command-line **Rock, Paper, Scissors** game written in Python where you play against the computer for a chosen number of rounds.

## Features
- **Custom Match Length:** Choose how many decisive games you want to play at the start.
- **Flexible Input Handling:** Reads only the first character (case-insensitive) of your input—so `Rock`, `rock`, `r`, or `R` all count as Rock.
- **Input Validation:** Prompts with `INVALID INPUT` if you enter anything other than a valid Rock, Paper, or Scissors choice.
- **Computer Opponent:** Uses Python's `random.choice()` to pick `Rock`, `Paper`, or `Scissors`.
- **Live Scoreboard & Final Result:** Displays updated User and Computer scores after each round, handles ties without consuming a win count, and announces the final winner at the end.

## Requirements
- Python 3.x (uses only the built-in `random` module)

## How to Run
1. Clone or download this repository.
2. Open a terminal in the project folder.
3. Run the script:
   ```bash
   python Rock_Paper_Scissors_Game.py
