[![make.fun · best-curling-game-20261228-2125](https://make.fun/badge/best-curling-game-20261228-2125.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![rank](https://make.fun/badge/best-curling-game-20261228-2125/Gavin3013184557/button-and-broom-curling/rank.svg)](https://make.fun/bounty/best-curling-game-20261228-2125/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![reward](https://make.fun/badge/best-curling-game-20261228-2125/Gavin3013184557/button-and-broom-curling/reward.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)

# Button & Broom — Curling

<!-- SPDX-License-Identifier: MIT -->

A complete, original curling game that runs **offline in a desktop browser**
from a single static file. No build step, no assets, no network requests.

## Play

Open [`game/index.html`](game/index.html) in a desktop browser — that's it.
You are **Red**; the computer plays **Yellow**. Classic match: 4 ends × 8
stones per team (or pick **Quick**: 2 ends × 4).

### Controls

| Action | Mouse | Keyboard |
|---|---|---|
| Aim | Move mouse | `←`/`→` |
| Curl (spin) | Mouse wheel | `A`/`D` |
| Charge & throw | Hold / release button | Hold / release `Space` |
| Sweep while sliding | Hold button + scrub ahead of the stone | Hold `Space` (broom auto-tracks) |
| Next end | Click | `Enter` |
| New match | **New match** button | `R` |

The dotted line previews your stone's curling path. Positive curl bends the
stone right as it slows; negative bends left. Sweeping melts a glossy trail
into the ice — it carries the stone farther and holds its line, but drains
the sweep-energy bar, so sweep where it matters.

### Rules implemented

- Teams alternate deliveries; the **hammer** (last stone of the end) starts
  with Yellow, passes to the team that did *not* score, and is retained on a
  blank end.
- A delivered stone that stops short of the far **hog line** without touching
  another stone is removed; stones leaving the sides or crossing the back
  line are out of play.
- The team with the stone closest to the **button** scores one point for
  every stone in the house that beats the opponent's best stone.
- The CPU reads the house and plays draws, guards and takeouts.
- Scoreboard tracks every end, totals, stones remaining, turn, and hammer.

## Files

- `game/index.html` — the entire game (HTML/CSS/JS, procedural art & sound).
- `screenshots/` — real screenshots of the game (see `BUILD_NOTES.md`).
- `main.ts` — Node 22+ entry program: copies `game/` + `screenshots/` to the output dir and writes `dossier.json` there via the vendored official kit library. Local run: `mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts`.
- `vendor/makefun-game.ts` — official make.fun kit library, copied unchanged (see `BUILD_NOTES.md` for provenance/hashes).
- `BUILD_NOTES.md` — build/self-test notes and the pre-submission checklist.
- `LICENSE` — MIT.

## Submission note (make.fun)

Prepared locally for the free make.fun bounty "Make the best curling game";
not yet submitted or published. `vendor/makefun-game.ts` is the official kit
file, byte-for-byte unchanged, and `main.ts` builds the dossier with its
`buildDossier(...)`. Screenshots are 1280x900 JPEGs under the kit's
262,144-byte-per-image cap.
