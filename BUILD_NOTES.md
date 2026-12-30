# Build notes — Button & Broom (best-curling-game-20261228-2125)

Prepared locally for the make.fun free bounty "Make the best curling game"
($100 pool, deadline 2027-01-04 21:25 UTC). **Nothing has been submitted,
published, or uploaded.** Awaiting the user's confirmation before any
submission step.

## What was built

- `game/index.html` (~40 KB, single file) — the complete game. Pure static
  HTML/CSS/JS, procedural canvas art and WebAudio sound, zero external
  assets, zero network requests (verified: no `http(s)://`, `fetch`, or
  `XMLHttpRequest` in the file). Opens directly from disk (`file://`).
- `main.ts` — zero-dependency dossier builder for Node 22+; `node main.ts`
  writes `dossier.json` (title, tagline, description, how-to-play, controls,
  features, game-file inventory with SHA-256, screenshot list, submission
  checklist).
- `README.md`, `LICENSE` (MIT, with `SPDX-License-Identifier: MIT`),
  `screenshots/` (4 real screenshots), `dossier.json` (generated).

### Gameplay

Top-down sheet with house (12/8/4 ft rings + button), tee/centre/back/hog
lines, hacks. You are Red vs CPU Yellow. Classic 4 ends × 8 stones or Quick
2 ends × 4. Mouse aim (+ `←`/`→`), curl via `A`/`D` or wheel with a dotted
trajectory preview, hold-to-charge power (mouse or `Space`), release to
throw. While the stone slides, hold mouse/`Space` and scrub ahead of it to
sweep: a glossy swept trail is painted on the ice, friction drops so the
stone carries farther and holds its line, limited by a sweep-energy bar.
Physics: friction + speed drag, late-bend curl, near-elastic equal-mass
stone collisions (takeouts/guards/draws), ice spray on impacts. Rules:
alternating delivery, hammer starts with Yellow, scoring team gives up the
hammer, blank end retains it, hog-line removal, side/back-line out-of-play
removal, house scoring (closest to button; count stones beating the
opponent's best). CPU chooses draws/guards/takeouts from the house state and
sweeps its own stones. Scoreboard shows per-end scores, totals, stones
remaining, turn highlight, and hammer badge; the ice itself carries an
`END x/y · HAMMER: … · score` chip so every screenshot shows end, hammer and
score together with the house, both teams' stones and the sweeping trail.

## How it was self-tested (2026-12-30)

Local Node is **v24.22.1** (`node --version`); `main.ts` uses only
erasable-type TypeScript and Node built-ins, so it also runs on Node 22
(`node main.ts` → `Wrote …/dossier.json`, "game files: 1, screenshots: 4").
Re-run after any file change so hashes/screenshot list stay current.

Browser test used the machine's Chromium (Chrome/158) under Xvfb, driven
over CDP (its `--headless --screenshot` mode is unavailable in this build,
so screenshots were captured with `Page.captureScreenshot` at 1280×900 from
the real rendered page):

1. **Load + console**: all four demo scenes and normal play loaded with an
   empty console (no errors, no warnings, no exceptions).
2. **Scripted throw** (`game/index.html?autotest=1`): a 53%-power draw with
   +0.6 curl settled at (326, 168) — inside the house near the button
   (310, 158) — and the turn passed to the CPU (`phase: cpuwait`,
   `thrown: {red: 1, yellow: 0}`).
3. **Full-match simulation**: driving the game's own
   deliver/physics/score functions through a Quick match (2 ends × 4 stones)
   completed all 16 deliveries, both end scorings, hammer changes, and
   reached `matchover` with a final score line — no errors. (The random
   scripted Red shots lost to the CPU both runs; the CPU is beatable with
   aimed play, and shot weight/curl were tuned from the autotest draw.)

Screenshot scenes are staged with `?demo=1..4`, which only seeds the real
game state/renderer (mid-end house, aim preview, sweeping, scored end);
normal play without a query string is unaffected.

### Screenshots (`screenshots/`)

| File | Shows |
|---|---|
| `01-mid-end-house-and-trail.jpg` | End 3/4, Red hammer, 2–1; both colours in the house, shot stone marked, guard, sweeping trail up the sheet, aim preview, scoreboard |
| `02-aim-curl-preview.jpg` | Charging at 54% with +1.4 curl, dotted curl preview into the house, power/spin/sweep meters |
| `03-sweeping-in-action.jpg` | Red stone sliding with broom sweeping ahead of it, fresh trail behind, "HARD!" sweep state, house + scoreboard |
| `04-end-scored-scoreboard.jpg` | End 3 scored (Red 2–0), banner, updated scoreboard/totals, hammer passed to Yellow |


## Submission-package preparation (2026-12-30, local only)

Nothing published, submitted, or uploaded in this step.

- Official kit downloaded from https://make.fun/c/best-curling-game-20261228-2125/kit
  (the bounty page's agent guide / make.fun/skill.md names this route; the
  submit dialog also links https://make.fun/api/bounties/best-curling-game-20261228-2125/kit.zip).
  Tarball sha256 a357aeb477802473af0e7ed06dd95d165b112180192af70070c9637e65a6b904
  (matches the response header x-kit-tarball-sha256); kit.json sha256
  30689a9adc79789cd687788a1d72bc1175a6dfacc784c65cf46c255023275695 (matches
  x-kit-sha256 / ETag); kit level 236. All 24 files listed in kit.json verified
  against their listed sha256 and size: no mismatches.
- `starter/vendor/makefun-game.ts` (56,282 bytes, sha256
  dc67187521b24025ff952f8c231485a6eb92d6d71d29edd2a08154ffb4376129) reviewed
  before running: imports only node:crypto, node:fs (read-only calls) and
  node:path; no network, no child processes, no writes. Copied unchanged to
  `vendor/makefun-game.ts` (hash re-verified after copy).
- `main.ts` rewritten on the kit starter's pattern: copies `game/` and
  `screenshots/` to `/output` (or `MAKEFUN_OUTPUT_DIR`) and writes
  `dossier.json` via `buildDossier(out, caps)` with the starter's caps
  (text 163,840 bytes; screenshots max 4 x 262,144 bytes; game max 993
  entries / 50,331,648 bytes / 1,000-byte paths), keeping the starter's
  refusal-report block.
- Screenshots: the original 1280x900 PNGs were 282-300 KB each, over the
  kit's 262,144-byte cap, so they were re-encoded as quality-88 JPEGs
  (120,657-133,259 bytes, same dimensions/content). Original PNGs kept
  outside the entry under `hidden_files/curling-original-png/`.
- Verified: `MAKEFUN_OUTPUT_DIR=out node main.ts` (Node v24.22.1) exits 0 and
  writes `out/dossier.json` (729,577 bytes, schema makefun/dossier/v1,
  cover 0, 4 images, sha256
  c91625a59a181e0f8714031c110f1ac49dbfc582dd943f6a88c3b9dbe2b17e59);
  a second run produced the identical hash. `game/index.html` still has no
  http(s)://, fetch, XMLHttpRequest, WebSocket, or external src/href.
  `out/` and `TRANSCRIPT_DRAFT.md` are gitignored; the old root
  `dossier.json` (pre-kit local format) was removed.

## Still needed before submitting (none done yet)

1. Public GitHub repository under the entrant's account (created after
   2026-12-28 21:25 UTC), topics including `makefun`; push this bundle and
   note the commit sha. Suggested name: `button-and-broom-curling`.
2. Transcript: the submit dialog takes a token from
   `npx -y @makefun/makefun submit transcript --bounty best-curling-game-20261228-2125`;
   that command uploads the agent transcripts and they are public on the
   entry page. See `TRANSCRIPT_DRAFT.md` (local, gitignored, awaiting user
   confirmation). Do not run it before the user confirms the exact scope.
3. Wallet: not bound yet. The dialog allows opening/submitting with a
   manually entered Solana address for payout, but claiming requires a
   verified/bound wallet. No wallet created or connected in this prep.
4. Submit before 2027-01-04 21:25 UTC (2027-01-05 05:25 Asia/Shanghai),
   free entry only: no payment, no betting.
