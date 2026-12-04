# Demineur (CLI Minesweeper)

A terminal-based implementation of the **Minesweeper** (*Démineur*) game written in C. Developed as a school project, it features two difficulty levels, ANSI-colored terminal graphics, ASCII art banners, recursive cell revealing, a built-in timer, and persistent high-score tracking.

> **Note :** While this documentation is in English, the in-game terminal prompts are in French.

---

## Features

* **Two Difficulty Modes:**
  * **Normal (`0`):** 9×9 grid with 10 mines.
  * **Hard (`1`):** 16×16 grid with 40 mines.
* **Recursive Flood-Fill:** Discovering an empty cell automatically reveals all adjacent safe cells.
* **Flag Management:** Place and remove flags to mark suspected mines (the available flag count matches the number of mines).
* **Colored Terminal UI:** Uses ANSI escape codes for bold text, green flags (`Y`), and red mines (`*`).
* **Timer & High Scores:** Tracks your completion time and saves winning runs to `high_score.txt`, which can be viewed at the end of each game.

---

## Prerequisites

* A C compiler (`gcc`)
* `make`
* A terminal supporting ANSI escape codes (Linux / macOS / WSL)

---

## Installation & Compilation

1. Clone or download the project repository.
2. Open a terminal in the project directory and compile using `make`:
   ```bash
   make
   ```
3. Run the game:
   ```bash
   ./demineur
   ```

---

## How to Play

1. **Enter your username** when prompted.
2. **Choose a difficulty mode:**
   * Enter `0` for **Normal** (9×9, 10 mines).
   * Enter `1` for **Hard** (16×16, 40 mines).
3. **Choose an action each turn:**
   * Enter `1` to **discover** a cell.
   * Enter `2` to **place or remove a flag**.
4. **Enter cell coordinates** using an uppercase column letter followed by the row number (e.g., `B7`):
   * **Normal mode:** Columns `A`–`I`, Rows `0`–`8`.
   * **Hard mode:** Columns `A`–`P`, Rows `0`–`15`.
5. **Win / Lose Conditions:**
   * **Victory:** Reveal all non-mine cells on the board. Your time is recorded in `high_score.txt`.
   * **Game Over:** Reveal a cell containing a mine.

### Board Legend

| Symbol | Meaning |
| :---: | :--- |
| `~` | Undiscovered cell |
| ` ` | Empty discovered cell (0 adjacent mines) |
| `1`–`8` | Number of adjacent mines |
| `Y` | Flagged cell |
| `*` | Mine |

---

## Usage Examples

### Starting a Game & Discovering a Cell

```text
Saisir un pseudo : Brawzzz
- Saisir 0 pour le mode normal 9*9 et 10 bombes
- Saisir 1 pour le mode difficile 16*16 et 40 bombes : 0

Voici la grille :

   A B C D E F G H I
0 |~|~|~|~|~|~|~|~|~|
1 |~|~|~|~|~|~|~|~|~|
2 |~|~|~|~|~|~|~|~|~|
3 |~|~|~|~|~|~|~|~|~|
4 |~|~|~|~|~|~|~|~|~|
5 |~|~|~|~|~|~|~|~|~|
6 |~|~|~|~|~|~|~|~|~|
7 |~|~|~|~|~|~|~|~|~|
8 |~|~|~|~|~|~|~|~|~|

Nombre de drapeaux disponibles : 10

- Saisir 1 pour découvrir une case
- Saisir 2 pour placer un drapeau : 1

Saisir les coordonnées de la case à découvrir (ex: B7) : B7
```
---

## Project Structure

```text
.
├── main.c          # Entry point, board allocation, game loop, and timer
├── Game.c / .h     # Core game logic (bomb placement, cell discovery, flagging, win check)
├── display.c / .h  # Board rendering, ASCII art banners, and high-score display
├── Player.c / .h   # Player creation and high_score.txt persistence
├── Case.h          # Cell data structure (item value and discovery/flag state)
├── color.h         # ANSI terminal color and screen-clearing macros
├── tools.c / .h    # Utility functions (stdin cleanup, stopwatch, score formatting)
└── makefile        # Build configuration
```