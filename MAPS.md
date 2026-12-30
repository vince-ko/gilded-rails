# Adding a map to Gilded Rails

Each map is one file in `maps/`. The game reads everything map-specific from it, so a new map needs no changes to the game code.

## What a map needs
- `maps/<id>.js` that registers `GR_MAPS.<id>` (copy `northeast.js` and edit it).
- Two images for the board, same size as `w` x `h` in the file: the painted map (`.webp`) and a grayscale height map (`.png`, white = high ground).
- Optional landmark pictures (`.webp`), listed in `landmarks`.
- One line in `index.html`: `<script src="maps/<id>.js"></script>`, right under the Northeast one.

## What goes in the file
| Field | What it is |
|---|---|
| `id`, `name` | Short id (no spaces) and the name players see |
| `ver` | Any short text. Change it when you renumber routes; older saved games are then ignored |
| `w`, `h`, `art` | Map size in map units and the two image file names |
| `text.intro`, `text.aria` | Intro paragraph on the start screen and a screen-reader description |
| `rules` | Only what differs from the defaults: `trains`, `pts` (points by route length), `perColor`, `locos`, `startCards`, `finalAt`, `longestBonus` |
| `cities` | `{name,x,y,R,H,lab}`; add `town:1` for a small town marker |
| `routes` | `[cityA, cityB, length, kind, locomotives, [colours]]`. kind: `''` normal, `'T'` tunnel, `'F'` ferry. Two colours = a double route |
| `locos` | Ferry locomotive counts, keyed `'CityA|CityB'` (names in alphabetical order) |
| `tickets` | Pairs of cities. Points are worked out from the distance |
| `landmarks`, `boats` | Pictures standing on the map and boats sailing on it |
| `freight` | Optional. Leave it out and the map plays without freight contracts |

The game checks the file when it loads. If something is wrong (a misspelled city, an unknown colour, a ticket with an unknown city) it says exactly what instead of failing quietly. A map that fails the check is hidden from the picker.

## How players pick
When there is more than one valid map, a **Map** row appears on the start screen. Choosing one reloads the game on that map. A link can also open a map directly: `?map=<id>`.

## Good to know
- Freight contracts are special to the Northeast map. A map with no `freight` block hides every freight screen and rule.
- Each profile has one saved game. A saved game from another map is ignored, and starting a new one replaces it.
- Open the site over `https://` (GitHub Pages does this). Opening `index.html` straight from a folder blocks the map pictures.
