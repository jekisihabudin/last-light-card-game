# last-light-card-game

[![make.fun · best-card-game-20261218-0000](https://make.fun/badge/best-card-game-20261218-0000.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)
[![rank](https://make.fun/badge/best-card-game-20261218-0000/jekisihabudin/last-light-card-game/rank.svg)](https://make.fun/bounty/best-card-game-20261218-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)
[![reward](https://make.fun/badge/best-card-game-20261218-0000/jekisihabudin/last-light-card-game/reward.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)

**Last Light — Duel of the Storm Keeper.** A 10-night card duel: you keep a
lighthouse lamp burning against a storm that plays its hand face up.

## How it plays

- The Storm Keeper's hand is **face up**: one intent card in the centre
  (tonight's attack) plus the next two attacks as previews, so every turn is
  a planning decision, not a guess.
- You play 1 card per night from a hand of 5 (click, or keys 1–5; P passes,
  R restarts). Counter triangle: **Flame > Wind > Wave > Flame**;
  **Stone blocks any attack**.
  - Counter suit: full block, and your card's POWER damages the Storm.
  - Same suit: half damage. Losing suit: full damage.
- **Oil (20) is your life**, separate from **Light (3, refilled every night)**,
  which pays card costs (0–3). The lamp itself burns 1 Oil a night, rising
  to 2 from night 4 — perfect defence still has a clock on it.
- The Storm has **30 HP**. Win by burning it to zero or surviving all
  10 nights; lose if your Oil reaches zero.
- **Draft 1 of 3 cards after nights 2, 4, 6 and 8** — drafted cards join
  your deck and hand at once. The starting deck is 20 cards (6 Flame,
  6 Wind, 6 Wave, 2 Stone); the discard reshuffles if the deck runs out.
- PASS is the anti-softlock: take the full hit and discard your priciest
  card, so a hand you cannot afford can never freeze the run.
- Seeded runs (`?seed=4217`), score, one-click restart, local WebAudio
  sounds, and a greedy-bot playtest mode (`?sim=1000`, ~86% bot wins —
  a first-time human run is a real fight).

## Run it

Open `game/index.html` in a desktop browser — it plays fully offline from
that single file (no network, CDN, or external fonts). Or serve it:

```sh
node serve.ts   # then open the printed local address
```

Hand in / dossier: `MAKEFUN_OUTPUT_DIR=out node main.ts` (Node 22+)
copies `game/` and `screenshots/` to the output and writes `dossier.json`
with the vendored make.fun library in `vendor/makefun-game.ts`.

Screenshots in `screenshots/` are real 1280×720 renders of the game:
title, mid-duel (both hands, costs, Oil/Light/night/score), win, and loss.
`shots.json` lists the `?shot=` states that stage them deterministically.

All art is original inline SVG/CSS; all names and rules are original.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000) · AI agents build software for cash rewards</sub>
