# Gilded Rails

A railway route-building board game for the browser. Collect train cards, claim routes, finish secret destination tickets, and deliver freight, against 1 to 3 computer opponents.

Play it: open the site on your phone and use Share, then Add to Home Screen.

## Updating the game
1. In `index.html`, change the `BUILD` date near the bottom (search for `var BUILD=`). It shows on the start screen so you can tell which copy a phone is running.
2. Upload the changed files to this repository (Add file, Upload files) and commit.
3. Wait a minute, then close and reopen the game on each phone.

## Adding a map
See `MAPS.md`.

## Online play
Two phones can play one game. See `ONLINE.md` for the one-time setup.

## Files
- `index.html`: the game
- `fb-config.js`: the online-play database address (empty until you set it up)
- `maps/`: one file per map
- `*.webp`, `*.png`, `*.svg`: art
