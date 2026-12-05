[![make.fun](https://make.fun/badge/best-space-exploration-game-20261204-1200.svg)](https://make.fun/bounty/best-space-exploration-game-20261204-1200)
[![rank](https://make.fun/badge/best-space-exploration-game-20261204-1200/LILI1211/starlight-surveyor/rank.svg)](https://make.fun/bounty/best-space-exploration-game-20261204-1200)
[![reward](https://make.fun/badge/best-space-exploration-game-20261204-1200/LILI1211/starlight-surveyor/reward.svg)](https://make.fun/bounty/best-space-exploration-game-20261204-1200)

# Starlight Surveyor — Space Exploration Game

An original top-down 2D space exploration game built for the make.fun bounty
“Make the best space exploration game”
($175, 50 places, ends Dec 7 2026 20:00 CST).

## What it is

Pilot the survey ship **Aurora** across a star sector. Visit all **7 worlds**,
collect **70 cargo**, before the **120-second** timer runs out — and before
fuel or hull runs out. Visiting all 7 worlds with 70 cargo wins.
Score = credits + time bonus + hull.

## The 7 worlds

| World | Resource | Cargo | Credits |
|---|---|---|---|
| Aurelia | Helium-3 | 12 | 120 |
| Thalassa | Water Ice | 10 | 90 |
| Ferrum | Titanium | 10 | 100 |
| Verdant | Bio Samples | 10 | 110 |
| Obsidia | Dark Matter | 12 | 150 |
| Cinder | Plasma Crystals | 8 | 80 |
| Xylos | Alien Relic | 8 | 200 |

Total cargo on offer is exactly 70, so every world matters. Landing refills
+15 fuel. Xylos's Alien Relic is the most valuable single find. Every world
has its own flavour line in the ship log when you land.

## Controls

- **W / ↑** — thrust (burns fuel)
- **A D / ← →** — turn
- **S / ↓** — reverse thrust
- **Click a planet** — autopilot to it (dashed green line; any manual key cancels it)
- **Click empty space** — cancel autopilot
- **Space** — brake
- **R** — restart
- Land by flying close to a planet **and slow** (under ~55 speed) — hold steady
  for a moment to dock. Too fast and you bounce off with a warning.

## HUD and log

Top bar shows time, fuel, hull, credits, cargo (x / 70), worlds (x / 7) and
your current **survey streak**, with fuel and hull bars underneath. The
right-hand panel lists all 7 survey targets (checked off when done) and a
scrolling **Ship Log** that records every landing, resource collected,
asteroid hit, fuel warning, and event.

## What makes it original

- **Survey streak (combo bonus):** land on planets quickly in a row and the
  streak builds — each landing within 15 seconds of the previous one raises
  it, and every landing at streak ×2 or higher pays +15 credits per streak
  level (×2 = +15 … ×7 = +90). Slow down and the streak resets.
- **Random events, 2 per run:** a solar flare (asteroids speed up 1.8× for
  12 s), a pirate drone (chases the ship for 20 s, a ram costs 5 hull), and
  a supply cache (+15 fuel, +25 credits, expires in 25 s). No two runs play
  the same.
- **Side objectives:** the SS Vostok derelict wreck (+150 credits to
  investigate), comets crossing the sector every ~25–40 s (+50 credits,
  1 in 4 is a golden comet worth +150), and wormholes Alpha & Beta — fly
  into one and come out the other.
- **Autopilot as a real mechanic:** click-to-fly for a relaxed run, manual
  flying for a fast one. The autopilot eases off as it nears a planet so the
  ship arrives slow enough to dock.
- **A living ship log:** landings, relic finds, comet sightings, fuel
  warnings, derelict logs, and wormhole jumps are all recorded as the story
  of your run, not just a score number.
- **Best score (local only):** best score and fastest win are saved in the
  browser on your own machine — nothing is sent anywhere.
- No copied art, names, sounds, or code from any commercial game.

## Hazards

- **Asteroids** (12 of them): a hit costs 10 hull, then a brief 1.2 s shield
  stops one rock eating the whole hull. Hull at 0 ends the run.
- **Fuel:** thrust burns it; at 0 you only drift. Land to refuel +15, or
  grab a supply cache. A low-fuel warning fires under 25.
- **Time:** 120 seconds. Run out and the mission fails.

## How to run

No install, no network needed. The game is static files under `game/`.

```sh
node serve.ts
# then open http://localhost:8080
```

Or serve `game/` with any static HTTP server and open `index.html`.
The file is fully self-contained: inline CSS + JavaScript, no
external requests, no copied commercial-game assets.

## Files

- `game/index.html` — the whole game (single self-contained file, ~37 KB)
- `main.ts` — make.fun entrypoint: copies `game/` + `screenshots/`
  to `/output` and writes `dossier.json`
- `vendor/makefun-game.ts` — make.fun dossier library, unchanged
- `serve.ts` — tiny local static server for `game/` (dev convenience)
- `screenshots/` — 4 real browser screenshots of the game
  (start, mid-play, win, fail)
- `README.md` — this file
- `LICENSE` — MIT
