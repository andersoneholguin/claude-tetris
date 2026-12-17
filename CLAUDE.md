# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Tetris in vanilla JavaScript with HTML5 Canvas: `index.html`, `style.css`, `game.js`. No dependencies, `package.json`, bundler or transpiler; keep it that way unless asked. The README and all UI text are in Spanish (the side panel labels are in English).

## Commands

There is no build step, linter or test suite. Changes are verified by playing in a browser.

```powershell
start index.html               # open directly
python -m http.server 8000     # or serve at http://localhost:8000
node --check game.js           # syntax check, if Node is installed
```

## Architecture

`game.js` is a single classic script (no modules) that calls `init()` on load. It looks up elements from `index.html` by id at the top level, so renaming an id means changing both files.

- **State** lives in module-level `let` variables, all reset by `init()` (also the restart button handler). New game state needs a reset there.
- **Color index is the piece identity.** `PIECES[type]` matrices are filled with the value `type` (1–7), which indexes `COLORS`. `board` cells store the same value (`0` = empty). Adding a piece type means updating `PIECES`, `COLORS` and the hardcoded `7` in `randomPiece()`.
- **Turn cycle:** `lockPiece()` → `merge()` → `clearLines()` → `spawn()`. Game over is detected only in `spawn()`, when the incoming piece already collides.
- **Two paths move the game forward:** the `requestAnimationFrame` loop (gravity) and the `keydown` handler (input). Both can reach `lockPiece()`, and therefore `endGame()`.
- **HUD updates are manual.** `updateHUD()` is called after input and after line clears; code that changes `score`, `lines` or `level` elsewhere must call it.
- **One overlay** (`#overlay`) serves both pause and game over, distinguished by the title text set in `togglePause()` / `endGame()`.

### Known bugs in the loop

- `togglePause()` never re-adds `hidden` to the overlay on resume, so "PAUSA" stays on screen while the game runs.
- `loop()` doesn't check `gameOver`. When gravity triggers `endGame()`, its `cancelAnimationFrame` targets the frame already executing, and `loop()` then schedules another one, so the game keeps ticking behind the overlay.

## Coupled values

- `<canvas id="board">` `width`/`height` in `index.html` must equal `COLS × BLOCK` by `ROWS × BLOCK`.
- `drawNext()` has its own cell size (`NB = 30`) and assumes a 4×4 grid, matching the 120×120 `#next-canvas`.
- The initial `dropInterval` is set in `init()`, and the per-level formula in `clearLines()` separately repeats the `1000` base.
- The README documents controls, scoring, speed formula and tunable constants; update it when changing any of them. The controls list in `index.html` also needs to match the `keydown` handler.
