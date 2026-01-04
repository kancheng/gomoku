# Gomoku (Five-in-a-Row) – HTML Canvas Demo

![Demo](demo.png)

A lightweight **Gomoku** game built with **HTML + JavaScript + Canvas**, featuring:

- PvP (Human vs Human) and PvE (Human vs AI)
- Simple AI (scoring-based): blocks threats (e.g., opponent open-four) and builds attack (e.g., open-three)
- Replay controls (Prev/Next + slider)
- Export/Import game record as JSON (includes summary + forbidden move logs)
- Multi-language UI with persistent language setting (localStorage)

## Live Demo

Open `index.html` directly in your browser.

## How to Run

1. Clone this repo (or download the files).
2. Open `index.html` with any modern browser (Chrome / Edge / Firefox).
3. Choose **Mode** (PvP/PvE), **Human color**, and **Language** from the UI.

## Rules (Renju-style restrictions for Black)

- **Black forbidden moves**: overline (6+), double-three, double-four  
- **Black wins only with exactly 5 in a row**
- **White wins with 5 or more**

## Export / Import

- **Export JSON**: includes `moves`, `summary`, `forbidden_events`
- **Import JSON**: paste JSON and load to replay or continue

## Languages

- [Deutsch](README.de.md)
- [Français](README.fr.md)
- [日本語](README.ja.md)
- [繁體中文](README.zh-Hant.md)
- [简体中文](README.zh-Hans.md)
