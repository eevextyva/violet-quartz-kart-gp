# Violet Quartz Kart GP

[![make.fun · best-kart-racer-game-20261222-1600](https://make.fun/badge/best-kart-racer-game-20261222-1600.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)
[![rank](https://make.fun/badge/best-kart-racer-game-20261222-1600/eevextyva/violet-quartz-kart-gp/rank.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)
[![reward](https://make.fun/badge/best-kart-racer-game-20261222-1600/eevextyva/violet-quartz-kart-gp/reward.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)

A sunset-soaked pseudo-3D kart racer that runs entirely in one HTML file.
Eight karts, three laps, glowing item boxes, drift boosts and slip-peels —
every kart, tree, grandstand and engine note is drawn or synthesised in
code. No external assets, no network requests, works offline.

## How to play

Open `game/index.html` in any modern browser (or serve the `game/` folder
with any static server). Press **START RACE**, wait for the countdown, and
beat seven rival racers — Violetta, Momo, Pepper, Basil, Cobalt, Sunny and
Noir — over 3 laps of the Violet Quartz circuit.

Grab the rainbow item boxes for a **Quartz Boost**, a **Bubble Shield**, or
a **Slip-Peel** to drop behind you. Hold drift through corners and release
for a mini-boost. Grass (well, violet turf) slows you down, so keep it on
the tarmac!

## Controls

| Action | Keys |
| --- | --- |
| Accelerate | ↑ / W |
| Brake | ↓ / S |
| Steer | ← → / A D |
| Use item | SPACE |
| Drift (release = mini-boost) | SHIFT |
| Pause | P or ESC |
| Restart | R |
| Mute | M |

Touch controls appear automatically on touch devices.

## Features

- Pseudo-3D segment-rendered circuit with hills, banked-feeling curves,
  rumble strips and a chequered start/finish line
- 7 AI opponents with names, colours, rubber-band pacing, boosts and peels
- Item system: boost, shield, slip-peel hazards (they can catch you too)
- Drift charging with particles and skid marks, off-track slowdown
- Position tracker, lap counter, race/lap timers, speedometer, live minimap
- Title screen, countdown, pause, results standings, instant restart
- Synthesised WebAudio sound: engine hum, countdown beeps, pickups, fanfare
- Demo modes for screenshots: `?demo=grid`, `?demo=race`, `?demo=item`,
  `?demo=finish` (autopilot drives; screenshots are real renders)

## Layout

- `game/index.html` — the whole game, self-contained
- `screenshots/` — 1-grid, 2-race, 3-item, 4-finish
- `main.ts` — copies `game/` + `screenshots/` to `$MAKEFUN_OUTPUT_DIR`
  (default `/output`) and writes `dossier.json` via `vendor/makefun-game.ts`
- `vendor/makefun-game.ts` — make.fun kit library, unmodified

## Licence

MIT — see `LICENSE`.

---

Entered on make.fun for the "Make the best kart racer game" bounty.
