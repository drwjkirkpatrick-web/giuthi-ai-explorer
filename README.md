# Giuthi — Interactive AI Explorer 🇰🇪

An educational interactive tool for understanding how game AI works, built around **Giuthi**, a traditional Kikuyu mancala board game from central Kenya.

## What Is Giuthi?

Giuthi (pronounced *gee-OO-thee*) is a mancala game played by the Kikuyu people of Kenya. The name means "to move" or "to transfer" in Kikuyu. It belongs to the ancient mancala family of games, played across Africa for over 1,000 years.

### How to Play

- **Board**: Two rows of pits (default 6 per row), with seeds in each pit
- **Goal**: Capture more seeds than your opponent
- **Sowing**: Pick up all seeds from one of your pits and drop them one-by-one into subsequent pits — clockwise or counterclockwise (your choice)
- **Relay sowing**: If your last seed lands in a non-empty pit, pick up all seeds there and continue in the **opposite direction**. This can chain multiple times!
- **Capture**: If your last seed lands in an **empty pit on your side** and you sowed into enemy territory, capture the seeds in the opposite pit
- **Chain captures**: After capturing, check the next pit — if it's also empty on your side with seeds opposite, capture those too
- **Starting rule**: You can only play from a pit with 2+ seeds (singletons can't be played)
- **Game end**: When neither player can move. Most seeds wins!

## What Makes This Different from Shisima?

This is the second game in a progression teaching game AI concepts:

| | Shisima | Giuthi |
|---|---|---|
| **Game type** | Alignment (3-in-a-row) | Mancala (sowing + capture) |
| **State size** | ~3,360 positions | 10¹⁵+ positions |
| **AI search** | Full game tree | Partial search + heuristic |
| **Key lesson** | Minimax basics | Heuristic evaluation + pruning visualization |
| **Repo** | [shisima-game-lesson](https://github.com/drwjkirkpatrick-web/shisima-game-lesson) | This repo |

## What Students Learn

- **Heuristic evaluation functions** — how AI judges positions it can't fully analyze
- **Alpha-beta pruning** — visualized in real-time, showing *why* pruning matters
- **Relay sowing** — nested loops with direction reversal (a real programming challenge)
- **Parameterized game engines** — board size, seed count, and search depth are all adjustable
- **AI "personality"** — weight sliders let students tune the AI's strategy and see how behavior changes

## Repository Contents

| File | Description |
|------|-------------|
| `index.html` | Complete interactive Giuthi game with AI visualization (single file, no dependencies) |
| `LESSON_PLAN.md` | 6-session curriculum for ages 10–17 |
| `starter/index.html` | Student template with 7 guided TODOs and answer keys |

## Features

### Interactive AI Visualization
- **Game tree panel** — see every position the AI evaluates, with pruned branches marked
- **Move evaluation panel** — each top-level move shown with its minimax score and capture status
- **Heuristic weight sliders** — adjust capture, position, mobility, and vulnerability weights in real-time
- **Search depth slider** — watch the tree grow from depth 1 to 5
- **Board size playground** — change from 5 to 10 pits and see branching factor explode
- **Animated relay sowing** — seeds visually hop pit-to-pit, with cascades shown step-by-step

### Educational Design
- Single HTML file — no installation, no dependencies, works in any browser
- Heavily commented code organized into 12 clearly-labeled sections
- Student template uses TODO-based scaffolding with hidden answer keys
- Lesson plan aligned with CSTA and ISTE standards

## Quick Start

1. Clone the repo:
   ```bash
   git clone https://github.com/drwjkirkpatrick-web/giuthi-ai-explorer.git
   ```
2. Open `index.html` in any web browser
3. Play against the AI and experiment with the visualization panels

For teaching: open `LESSON_PLAN.md` for the full curriculum, and give students `starter/index.html` to complete.

## The 7 Student TODOs

| TODO | Topic | What Students Write |
|------|-------|---------------------|
| #1 | Game state | `createGame()` — initialize the board |
| #2 | Sowing order | `buildSowOrder()` — the circular path of pits |
| #3 | Legal moves | `getValidMoves()` — find playable pits |
| #4 | Move execution | `executeMove()` — sowing + relay + capture trigger |
| #5 | Captures | `performCaptures()` — chain capture logic |
| #6 | Evaluation | `evaluate()` — the AI's heuristic judgment |
| #7 | Minimax | `minimax()` — alpha-beta pruning search |

## Progression Path

| Game | Complexity | Key Concept | Status |
|------|-----------|-------------|--------|
| Shisima | ★☆☆☆☆ | Minimax basics | ✅ [Done](https://github.com/drwjkirkpatrick-web/shisima-game-lesson) |
| **Giuthi** | ★★☆☆☆ | **Heuristics + pruning visualization** | **This repo** |
| Kiothi | ★★★☆☆ | State tracking + pre-game setup | Planned |
| Bao la Kiswahili | ★★★★★ | Complex captures, tournament AI | Future |

## Cultural Note

Giuthi is one of many mancala variants played across Africa. This project aims to celebrate Kenyan cultural heritage while teaching computer science. The game is traditionally played with seeds or pebbles in holes in the ground or carved wooden boards — no special equipment required, which is part of its enduring accessibility.

## License

Free for educational use.