# Emberwater — A Dusk Fishing Day

[![make.fun LIVE](https://make.fun/badge/best-fishing-game-20261213-1200.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200)
[![make.fun LIVE rank](https://make.fun/badge/best-fishing-game-20261213-1200/cryoras/makefun-fishing-game-dec14/rank.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200)
[![make.fun LIVE reward](https://make.fun/badge/best-fishing-game-20261213-1200/cryoras/makefun-fishing-game-dec14/reward.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200)

Built for [Make the best fishing game](https://make.fun/bounty/best-fishing-game-20261213-1200) on make.fun.

A complete fishing game on a sunset lake, in one static HTML file with no
network requests and no dependencies. Every fish, sound and ripple is drawn
and synthesised in code.

## How to play

- **Aim** with the mouse (or arrow keys). **Hold** Space or the mouse button
  to charge your cast and **release in the gold zone** to land on the ring —
  a perfect cast draws rarer fish.
- **Wait** for the bobber to plunge, then **press fast** to hook. Pressing
  early scares the fish away.
- **Reel** by holding; **ease off during a surge** or the tension meter
  maxes out and the line snaps.
- **Sell** each catch (species, weight and price on the catch card) or
  **release** it for a few more seconds of dusk.
- **Shop & log** (B): spend coins on a better rod, braided line, glow bait
  or lantern oil, and see exactly what the day was worth.
- Beat the **daily quest** before dark, then fish another day with a bigger
  target. Nine species from Ember Minnow to the legendary Moon Koi (and the
  occasional Old Boot).

Keys: Space/mouse cast-hook-reel · ←/→ aim · B shop & log · S sell ·
X release · P pause · M mute · R restart.

## Run it

Open `game/index.html` in a desktop browser, or serve it:

```
node serve.ts        # http://localhost:8080
```

Hand-in program (copies `game/` + `screenshots/` to `/output` and writes
the dossier):

```
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

MIT licensed.
