# Ian's Sudoku

A colourful sudoku game with 120 levels in three difficulties.

- **Easy** — levels 1–40, 10 hints each
- **Medium** — levels 41–80, 10 hints each (unlocks after 7 Easy levels)
- **Hard** — levels 81–120, 10 hints each (unlocks after 7 Medium levels)

When a row, column or 3×3 box is finished, every number in it turns rainbow. Unused hints from a level carry over to the next level number; if more than 50 are left, only a quarter carry over (rounded to the nearest). Finishing a level for the first time earns 10,000 coins plus diamonds (Easy 20, Medium 40, Hard 60); 10,000 coins buy 1 extra hint (not while coins are below zero), a short in-game ad gives 10, and the Shop lists every diamond deal in layers (20 diamonds = 500 coins, 40 = 1,000, … up to 4,000 = 100,000 in 200 layers, plus an all-in layer). Progress saves in the browser, and a short save code moves it between devices.

## Files

- `index.html` — the web version (loads fonts from Google Fonts). This is the page to deploy.
- `ians-sudoku.html` — the offline version with fonts built in. Double-click to play without internet.

No build step: it's a single static HTML file.
