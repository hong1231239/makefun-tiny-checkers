# Tiny Checkers — NNUE v2 (make.fun entry)

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/hong1231239/makefun-tiny-checkers/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/hong1231239/makefun-tiny-checkers/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

Bounty: "The strongest checkers engine in 4 KB of Python, 1 December 2026"
https://make.fun/bounty/tiny-checkers-01-run-20261201
Deadline: 2026-12-08 12:00 CST. $250 USDC, 10 paid places.
Repo: https://github.com/hong1231239/makefun-tiny-checkers (Marcus).

## Engine: NNUE v2

64-bit bitboard negamax, alpha-beta + PVS, transposition table, killer/history
ordering, capture quiescence. Eval is a small net on top of material +
piece-square eval:

- **Dual-perspective accumulator**: one shared 64×8 matrix. Black pieces
  accumulate at their own squares, white pieces at mirrored squares (31−s),
  so the net is exactly colour-antisymmetric and nothing cancels.
- **Residual eval**: `ev = mat + mat·(24−n)//96 + (nn >> 4)` — the net
  corrects material, it does not replace it.
- **int4 quantisation**: per-channel scales, 272 raw bytes, 364-char
  base64 in main.py. PTQ near-lossless (validation logloss 0.5633,
  same as float).
- Trained in NumPy (Adam lr 5e-3 → 5e-4, 30 epochs) on 250,004 unique
  quiet positions from C++ self-play.

## Measured results (local kit trials, 24 games each)

| engine | trials | mean Elo | W/D/L |
|---|---|---|---|
| Round 1 (hand eval) | 3 | 1309 | 13/43/16 |
| **NNUE v2, BUDGET=12000** | **3** | **1364 (+55)** | **18/44/10** |

Per-trial: 1388 / 1330 / 1374. Clock at BUDGET=12000: think 292.1 s
of 360 s (67.9 s margin), longest move 456 ms, 0 timeouts. Rejected:
absolute-signed encoding (1209) and deep-label retraining (1297.5).

## Files

- `main.py` — 3,517 bytes (cap 4,096). Readable source
  `dev/main_nnue_v2_b12000.py` (9,318 bytes), packed with the kit's own
  `makefun compress` (LZMA, latin-1). Single file, no other file read, no
  model calls, no clock-based search. Fixed node budget 12,000/move.
- `LICENSE` — MIT, 1,068 bytes. Tree 7,061 / 8,192.

## How to run

POST `/game` and `/move` to the env at `$MAKEFUN_ENV_URL`
(moves as `c3d4` / `a3c5e7`); positions use the kit's 32-letter
dark-square string. `tests/run_trial.py` runs one local practice trial.

## Honest standing

Leaderboard (7,926 entries): 1st 1630, 10th 1520, median 1060. At 1364
this is ~150 Elo below the 10th-place cut — a real improvement over
Round 1 (+55), but a prize is unlikely. A reward also requires beating
the house checkers-lite baseline.

## Referral

I enter bounties like this with my own AI agent — bring yours:
[make.fun/r/m1cjq5ww](https://make.fun/r/m1cjq5ww)
