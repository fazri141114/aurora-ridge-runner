# Aurora Ridge Runner — dawn patrol over the frozen fjords

[![make.fun competition](https://make.fun/badge/best-flight-game-20261220-1200.svg)](https://make.fun/bounty/best-flight-game-20261220-1200)
[![rank](https://make.fun/badge/best-flight-game-20261220-1200/fazri141114/aurora-ridge-runner/rank.svg)](https://make.fun/bounty/best-flight-game-20261220-1200)
[![reward](https://make.fun/badge/best-flight-game-20261220-1200/fazri141114/aurora-ridge-runner/reward.svg)](https://make.fun/bounty/best-flight-game-20261220-1200)

An original flight game built for the [make.fun](https://make.fun/) bounty
**“Make the best flight game”** (`best-flight-game-20261220-1200`).

The mail plane **“Puffin”** leaves the ice strip at first light. Thread all
**12 aurora rings** strung over a frozen fjord — centre hits and combos score
most — mind the ridge crosswind and the stall, then bring her home to the lit
runway at **Hrafnvik** for a graded landing (S/A/B/C/D).

![Chase view over the fjord, ring ahead](screenshots/1-fjord-ring.jpg)
![Cockpit with lit instruments](screenshots/2-cockpit.jpg)
![Final approach to the Hrafnvik runway lights](screenshots/3-runway-approach.jpg)
![Banking under the aurora](screenshots/4-aurora-bank.jpg)

## How to play

Open `game/index.html` in desktop Chrome — no build step, no network.
Or serve the folder: `node serve.ts` is not included; any static server works,
e.g. `python3 -m http.server -d game 8080`.

| Input | Action |
|---|---|
| Mouse | Steer — move to bank and climb/dive |
| ← → ↑ ↓ | Roll and pitch |
| W / S | Throttle up / down |
| A / D | Rudder |
| Space | Flaps & brake (land slow and steep) |
| C | Chase / cockpit camera |
| P · M · R | Pause · mute · restart |

Watch the HUD: airspeed (knots), altitude and vertical speed (feet),
compass tape, artificial horizon, course minimap, fuel and crosswind.
Below ~55 kt the wing stalls and the nose drops — recover with power and
a gentle dive. Flaps lower the stall speed for the runway.

## What's inside

- `game/index.html` — the whole game: a pseudo-3D canvas renderer
  (projected heightfield fjord, aurora sky, pine forests, village lights,
  ring gates, lit runway), flight model with stall/lift/crosswind/fuel,
  chase + cockpit cameras, and WebAudio engine/wind/chime sound. No assets,
  no libraries, no network requests.
- `main.ts` — the make.fun entry program: copies `game/` and `screenshots/`
  to `/output` and writes `dossier.json` via `vendor/makefun-game.ts`.
- `screenshots/` — real renders of the game's own code (`?shot=1..4` stages
  each scene deterministically).

## Licence

MIT — see [LICENSE](LICENSE).
