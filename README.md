# EMBERWATER — Volcano-Lake Night-Market Fishing

[![make.fun](https://make.fun/badge/best-fishing-game-20261213-1200.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200)
[![rank](https://make.fun/badge/best-fishing-game-20261213-1200/aam110/makefun-fishing-game-20261213/rank.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200)
[![reward](https://make.fun/badge/best-fishing-game-20261213-1200/aam110/makefun-fishing-game-20261213/reward.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200)

Fish a volcanic crater lake by lantern light as **Mira of the Lantern Pier**, then
sell the day's catch at the floating night market. A complete fishing game in one
static page: **5 named waters, 12 named species, 4 baits, rod/line/net upgrades,
quests, a catch log and a shop that shows what the day was worth.**

Competition: https://make.fun/bounty/best-fishing-game-20261213-1200?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200

## How to play

Open `game/index.html` in a desktop browser — no network, no build step.

- **SPACE / mouse hold** — charge the cast, release to throw (gold zone = deep water)
- **SPACE / click** — strike the instant the bobber plunges
- **Hold SPACE** — reel the fish in; ease off when line tension enters the red or it snaps
- **1–5** — move between Lantern Pier, Ember Caldera, Mistfall Reeds, Obsidian Deep, Firefly Shallows
- **Q** — change bait (Rice Ball, Glow Worm, Ember Shrimp, Moon Moth)
- **B** — night-market shop (click BUY rows) · **S** — sell the day's catch

Species range from the Copper Minnow to the Caldera Leviathan and the legendary
Pale Lanternfish. Heavier, rarer fish are worth more coins; better bait, rod, line
and net upgrades shift the odds. Each day has a quest, and the catch log always
shows the running day value.

## Layout

- `main.ts` — Node 22 entrypoint: copies `game/` + `screenshots/` to the output
  directory and writes `dossier.json` via `buildDossier`
- `vendor/makefun-game.ts` — kit library, unchanged
- `game/index.html` — the whole game (canvas, synthesized WebAudio, no assets)
- `screenshots/` — 4 real renders of the game (`?shot=1..4` staged states)
