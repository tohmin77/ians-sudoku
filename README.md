# Ian's Sudoku

A colourful sudoku game with 120 levels in three difficulties.

- **Easy** — levels 1–40, 25 hints each
- **Medium** — levels 41–80, 30 hints each (unlocks after 7 Easy levels)
- **Hard** — levels 81–120, 35 hints each (unlocks after 7 Medium levels)

Unused hints from a level carry over to the next level number. Finishing a level for the first time earns 10,000 coins; 600 coins buy 2 more hints (not while coins are below zero). Each new level also gives 5 diamonds, and every 20 diamonds swap for 500 coins, and a short in-game ad gives 10. Progress saves in the browser, and a short save code moves it between devices.

## Files

- `index.html` — the web version (loads fonts from Google Fonts). This is the page to deploy.
- `ians-sudoku.html` — the offline version with fonts built in. Double-click to play without internet.

No build step: it's a single static HTML file.
