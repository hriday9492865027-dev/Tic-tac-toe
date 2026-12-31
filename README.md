# Tic-tac-toe

**Grid Arcade** is an installable Progressive Web App (PWA) containing five classic board, logic, and strategy games with light/dark theme support, offline play, and optional sound effects.

## Games Included

- **Tic Tac Toe**: Play **vs AI** (Easy, Smart, or unbeatable **Max** minimax) or **2 Players** locally, choose **X** or **O**, animated winning line, and persistent score tracking.
- **Mega Tic Tac Toe (Ultimate 9×9)**: Authentic Ultimate Tic Tac Toe sending rules, active mini-board spotlight, free-choice fallback when a target board is claimed or full, last-move highlight, Undo, **2 Players** or **vs AI** (Easy / Smart), and built-in rules summary.
- **Sudoku 3×3**: Quick mini Sudoku (`1–3`, unique in every row and column) with **Easy / Medium / Hard** puzzles, timer + Pause, streak & solved counters, Notes, Undo, Erase, Hint, and Check Board.
- **Sudoku 9×9**: Classic 9×9 Sudoku with unique-solution **Easy / Medium / Hard** puzzles (42, 33, and 26 clues), smart row/column/box/digit highlighting, live conflict and mistake tracking, **Pencil Notes** (plus one-click **Fill Pencil Notes**), auto-clearing peer notes, Undo, smart Hint, responsive mobile number pad, and full keyboard support (`1–9`, arrow keys, `N` for notes, `H` for hint, `Ctrl+Z` to undo).
- **Snakes & Ladders**: Play **vs Computer** or **2 Players** locally on an illustrated 10×10 board with 7 golden wooden ladders, 7 curvy gradient snakes, animated tumbling 3D-style dice, step-by-step hopping pawns, curved snake-slide & ladder-climb animations, bonus turn on rolling **6**, exact-100 finish rule, pace toggle (`Normal` / `Fast`), move feed, stats, win confetti, and `Space` / `Enter` roll shortcut.

## Install as an App (PWA)

When deployed on HTTPS (such as **Vercel**):
- **Android / Desktop (Chrome, Edge)**: Click the **Install App** button in the header (or the install icon in the address bar).
- **iOS (Safari)**: Tap **Install App** for quick instructions, or use **Share → Add to Home Screen**.

Once installed, Grid Arcade runs in standalone mode and caches its shell via `sw.js` so it works offline while pulling fresh updates automatically whenever you push new changes.

## Deployment

Includes `vercel.json` for zero-build static hosting on Vercel. Import this repository in Vercel and every push to `main` will automatically deploy.
