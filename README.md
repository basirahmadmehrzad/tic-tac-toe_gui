# Tic-Tac-Toe GUI Game (Python)

A Tic-Tac-Toe game built with **Python (Tkinter)**, played in one window.

- One-window GUI (no pop-ups)
- Player name input
- 5-round match system with a final summary
- Highlighted winning line
- Turn animation
- Sound effects (click, win, draw)
- Fullscreen mode (F11 / Esc)

This project was developed as a learning and portfolio project.

## Screenshots

| Start screen | Gameplay | Match over |
|---|---|---|
| ![Start screen](assets/start_screen.png) | ![Gameplay](assets/gameplay.png) | ![Match over](assets/match_over.png) |

## How to run

You need Python 3 with Tkinter (included in the installer from python.org).

```bash
git clone https://github.com/basirahmadmehrzad/tic-tac-toe_gui.git
cd tic-tac-toe_gui
python3 main.py
```

On macOS, the Python that ships with the system uses an old Tk and prints a deprecation warning.
A recent Python from python.org avoids it.

## How it works

- Player 1 is X, Player 2 is O. The starting player alternates every round.
- A match has 5 rounds. The score counts wins and draws, and the summary screen shows the overall winner.
- Press F11 for fullscreen and Esc to leave it.

## Technologies

- Python 3
- Tkinter (GUI)
- `winsound` on Windows, with a system bell fallback on other platforms
