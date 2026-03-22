# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a collection of browser-based games — plain HTML files with embedded CSS and JavaScript. No build tools, no dependencies, no server required.

## Running the Games

Open any file directly in a browser:

```bash
open tictactoe.html   # 3x3 classic
open tictactoe2.html  # 4x4 variant
```

## Architecture

Each game is a single self-contained `.html` file with three sections:

- **CSS** (in `<style>`) — dark theme using a `#1a1a2e` / `#16213e` / `#0f3460` palette, with `#e94560` for X and `#a8dadc` for O
- **HTML** — minimal structure: board grid, status text, control buttons, scoreboard
- **JavaScript** (in `<script>`) — all game logic inline, no frameworks

### tictactoe.html (3x3)
- Win detection via 8 hardcoded winning lines
- CPU uses full **minimax** (exhaustive, always optimal)

### tictactoe2.html (4x4)
- Win condition: 4 in a row (horizontal, vertical, diagonal)
- Winning lines are computed programmatically at startup
- CPU uses **alpha-beta pruning** with a heuristic evaluator (minimax is too slow for 4×4); search depth scales with how full the board is

Both games share the same UI pattern: 2-player by default, toggle to vs CPU mode, persistent score tracking across games within a session.

## Git Workflow

After completing any meaningful piece of work, commit and push to keep progress tracked on GitHub:

```bash
git add .
git commit -m "your message here"
git push
```

**Commit message guidelines:**
- Use present tense, imperative style: `add`, `fix`, `update`, `remove` — not `added` or `adding`
- Be specific about what changed: `fix CPU move bug in 4x4 diagonal check` not `fix bug`
- One logical change per commit — don't bundle unrelated changes together

**Examples of good commit messages:**
```
add 4x4 tic tac toe variant with alpha-beta CPU
fix win detection missing anti-diagonal case
update scoring to persist across mode switches
```
