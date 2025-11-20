# Sudoku Master 🧩

A fully interactive, responsive Sudoku game built with vanilla JavaScript and Tailwind CSS. It features multiple difficulty levels, a note-taking mode, and mistake tracking.

## 🎮 Features

* 3 Difficulty Levels: Start with Easy, Medium, or Hard puzzles.

* Smart Game Logic:
  * Mistake Counter: You have 3 lives! The game tracks errors and ends if you make 3 wrong moves.
  * Hint System: Stuck? Use up to 3 hints per game to reveal a correct number.

  * Score Tracking: Tracks your current score as you play.

* Tools for Players:

  * Notes Mode (Pencil): Toggle "Notes" to write small candidate numbers in cells without committing.

  * Erase: Quickly clear mistakes or remove specific notes.

  * Keyboard Support: Full support for arrow keys and number inputs.

* Modern UI/UX:

  * Mobile Responsive: Optimized for phones with a custom on-screen number pad.

  * Visual Feedback: Highlights selected rows, columns, and boxes. Flashes red for errors.

## 🚀 How to Play

1. Select Difficulty: Choose your challenge level from the main menu.

2. Fill the Grid: Click a cell and use the number pad (or keyboard 1-9) to fill it.

3. Use Notes: Click the Notes button (pencil icon) to switch to candidate mode. This lets you jot down possibilities in a cell.

4. Watch Your Lives: If you place a wrong number, you lose a life. 3 strikes and it's Game Over!

5. Win: Fill the entire board correctly to win.

## 🛠️ Tech Stack

* HTML5

* CSS3 (Tailwind CSS via CDN)

* JavaScript (ES6+)

* FontAwesome (for icons)

## 📦 Installation

Since this project uses a single file structure, you don't need to install npm or run build commands.

1. Clone the repository:

git clone https://github.com/keshavkalani15/sudoku-master.git

2. Navigate to the folder:

cd sudoku-master


3. Play:
Simply open the index.html file in your web browser.

## 🌐 Live Demo

You can play the game online here:
https://keshavkalani15.github.io/sudoku-master/
