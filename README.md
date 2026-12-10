# Ian's Sudoku

A colourful sudoku game with 80 levels in three difficulties.

- **Easy** — levels 1–20, 10 hints each
- **Medium** — levels 21–40, 10 hints each (unlocks after 7 Easy levels)
- **Hard** — levels 41–60, 10 hints each (unlocks after 7 Medium levels)
- **Impossible** — levels 61–80, only 5 numbers given, 50 hints each (unlocks after 7 Hard levels). With so few clues there are many answers: any number that still lets the board be finished counts as right. On Impossible levels, if more than 70 hints are left, half carry over instead. Impossible levels give 500 diamonds every time they're finished, replays included.

When a row, column or 3×3 box is finished, every number in it turns rainbow. Unused hints from a level carry over to the next level number; if more than 50 are left, only a quarter carry over (rounded to the nearest). Finishing a level for the first time earns 10,000 coins plus diamonds (Easy 20, Medium 40, Hard 60, Impossible 500); 10,000 coins buy 1 extra hint (not while coins are below zero), a short in-game ad gives 20, and the Shop lists every diamond deal in layers (20 diamonds = 1,000 coins, 40 = 2,000, … up to 4,000 = 200,000 in 200 layers, plus an all-in layer). A Highlight button lets you colour any squares you like (the Erase button brings out an eraser to drag over squares and rub out colours, numbers and notes) (the board no longer shades rows, columns and boxes by itself). A How to play button (home screen and in each game) explains all of this. Progress saves in the browser, and a short save code moves it between devices.

## Files

- `index.html` — the web version (loads fonts from Google Fonts). This is the page to deploy.
- `ians-sudoku.html` — the offline version with fonts built in. Double-click to play without internet.

No build step: it's a single static HTML file.
