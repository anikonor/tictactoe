# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A single-file Tic Tac Toe game: `tictactoe.html`. No build system, no dependencies, no package manager.

## Version Control

Commit and push to GitHub after every meaningful change. Use clear, specific commit messages describing what changed and why. Never let work accumulate without being pushed — each logical unit of work (bug fix, feature, refactor) should be its own commit.

## Running

Open `tictactoe.html` directly in any browser. No server needed.

## Architecture

Everything lives in one HTML file with three sections:

- **CSS** (lines 7–100): Dark theme using a `#1a1a2e` background palette. Win highlight uses box-shadow on `.cell.win`.
- **HTML** (lines 102–126): Static 3×3 grid of `.cell` divs with `data-i` indices 0–8, plus a scoreboard and restart button.
- **JS** (lines 127–188): Vanilla JS with no framework.
  - `WINS` — hardcoded array of all 8 winning index triples.
  - `board` — flat 9-element array of `''`, `'X'`, or `'O'`.
  - `init()` — resets board state and DOM (does not reset `scores`).
  - `checkWin()` — iterates `WINS` and returns the winning triple or `null`.
  - Click handler on each cell drives all game logic; `over` flag prevents moves after game ends.
  - `updateScore()` — syncs `scores` object to `#sx`, `#so`, `#sd` DOM elements.
