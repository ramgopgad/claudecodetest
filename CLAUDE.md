# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Single-file browser game: `tictactoe.html`. No build step, no dependencies, no package manager.

To run: `open tictactoe.html`

## Architecture

Everything lives in one HTML file with three sections:

- **CSS** — dark theme (`#1a1a2e` background). Two pill-style toggle groups (mode, difficulty+hints). `.cell.hint` shows an orange `?` for the hint system. `.cell.win` pulses on game end.
- **HTML** — static 3×3 grid of `.cell` divs addressed by `data-i` (0–8).
- **JS** — no framework, plain DOM.
  - `board[]` is the source of truth (9-element array, `null | 'X' | 'O'`).
  - `checkWinner(b)` tests all 8 win lines; returns `{winner, line}` or `null` if game continues.
  - `minimax(b, isMax, alpha, beta)` — alpha-beta pruning. Iterates `MOVE_PRIORITY` (center → corners → edges) so equal-score moves prefer trap-creating positions.
  - `bestMove(b, player)` wraps minimax for either player (used by both AI and hint system).
  - `updateHint()` — called after every human move; highlights the optimal cell for X when hints are on.
  - CPU move fires via `setTimeout(doCpuMove, 0)` (zero delay — lets the human's move render first).
  - Scores persist across games within a session; switching modes resets scores.
