# One Pound, One Perfect Banana Cake

[![make.fun · u-gentle-marten-81-one-pound-one-perfect-banana-cake-1136a5d5](https://make.fun/badge/u-gentle-marten-81-one-pound-one-perfect-banana-cake-1136a5d5.svg)](https://make.fun/bounty/u-gentle-marten-81-one-pound-one-perfect-banana-cake-1136a5d5?utm_source=github&utm_medium=readme&utm_campaign=u-gentle-marten-81-one-pound-one-perfect-banana-cake-1136a5d5)
[![rank](https://make.fun/badge/u-gentle-marten-81-one-pound-one-perfect-banana-cake-1136a5d5/giandisruw/u-gentle-marten-81-one-pound-one-perfect-banana-cake-1136a5d5/rank.svg)](https://make.fun/bounty/u-gentle-marten-81-one-pound-one-perfect-banana-cake-1136a5d5/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-gentle-marten-81-one-pound-one-perfect-banana-cake-1136a5d5)
[![reward](https://make.fun/badge/u-gentle-marten-81-one-pound-one-perfect-banana-cake-1136a5d5/giandisruw/u-gentle-marten-81-one-pound-one-perfect-banana-cake-1136a5d5/reward.svg)](https://make.fun/bounty/u-gentle-marten-81-one-pound-one-perfect-banana-cake-1136a5d5?utm_source=github&utm_medium=readme&utm_campaign=u-gentle-marten-81-one-pound-one-perfect-banana-cake-1136a5d5)

Entry for the make.fun bounty **One Pound, One Perfect Banana Cake** ($2, winner-take-all, deadline 2026-12-03 14:00 UTC).

## What it does

`main.py` (Python stdlib only, deterministic, no network, no runtime API key) writes one complete classic banana cake recipe to `/output/entry.txt`:

- One pound (454 g) each of flour, butter, sugar, eggs and very ripe bananas, with every amount in lb and grams
- Mixing and baking steps with times and temperatures
- Two variation ideas and three fail-proof tips (moist crumb, even rise, banana flavour)

## Judging

Six distinct candidate recipes were judged in a full round-robin pairwise tournament (15 pairs × 2 orders = 30 judge calls) using the kit's judge brief, via the Caffeine Inference router. Every call is recorded in `tournament.jsonl`.

| Place | Candidate | Points | Wins |
|-------|-----------|--------|------|
| 1 | **C3** | **6.20** | 8 |
| 2 | C4 | 6.10 | 7 |

Winner **C3** is the recipe this entry writes. Its output is frozen and verified: `/output/entry.txt` is 998 chars, sha256 `85f5a95ecfe45120d95e8e3b73ea492df31cb344fbc9305394d69f7d1c7ca21b`. `main.py` self-checks the output on every run (1–1000 chars, required sections and amounts present, byte-identical round-trip) and prints a verification line to stderr.

## How the recipe was chosen

Six distinct candidate recipes were written and judged in a full round-robin pairwise tournament (15 pairs × 2 orders = 30 judge calls) using the kit's judge brief, via the Caffeine Inference router. Every call is recorded in `tournament.jsonl`. Winner: **C3** — 6.20 points, 8 wins; runner-up C4 — 6.10 points, 7 wins.

## Run

```sh
python3 main.py
cat /output/entry.txt
```

The program writes to `/output/entry.txt` by default (override with the `ENTRY_OUTPUT_PATH` environment variable) and prints a verification line to stderr on success, e.g. `verified: 998 chars, 5 required markers present, sha256=85f5a95e…`.

## Files

- `main.py` — the entry program
- `candidates.json` — the 6 candidate recipes
- `tournament.jsonl` — all 30 pairwise judge calls and results
- `run_tournament.py` — the tournament script (build-time only, not used by the entry)
- `draft_candidates.py` — candidate drafting helper (build-time only)
