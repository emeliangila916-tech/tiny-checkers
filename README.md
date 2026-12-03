[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/emeliangila916-tech/tiny-checkers/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/emeliangila916-tech/tiny-checkers/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

# Tiny Checkers — a 4 KB checkers engine

An engine for [make.fun's "The strongest checkers engine in 4 KB of Python" competition](https://make.fun/bounty/tiny-checkers-01-run-20261201) (`tiny-checkers-01-run-20261201`): 8x8 English draughts in the
OpenSpiel dialect, played against a ladder of house engines.

## How it plays

- **Search:** negamax alpha-beta with iterative deepening to a fixed node
  budget (40,000 nodes a move; less in dead-drawn shuffling near the
  40-quiet-ply draw), transposition table, killer moves and a history table.
- **Quiescence:** the search goes on past its depth through every capture
  the rules force, so a leaf is never a position with a capture to make.
- **Evaluation:** material (man 100, king 150) plus piece-square terms for
  men (advance, back-rank guards) and kings (centralisation), a term that
  makes the side ahead in material more ahead as pieces come off, and a
  small mobility term in quiet positions.
- **Rules:** compulsory capture with a free choice, multi-jumps must go on
  with the same piece, crowning ends the move, no flying kings, a side with
  no legal move loses, 40 quiet plies draw the game.
- **Determinism:** no clock and no randomness anywhere — the same positions
  always get the same moves, so a replay matches the live trial.

## Files

- `main.py` — the whole engine, packed with the kit's `makefun compress`
  from `engine.py` (the readable source, kept beside it, not committed).
  3,419 bytes as committed, Python 3.13 standard library only.
- `LICENSE` — MIT.

## Local results

Practice trial 0 (the kit's own env + scorer), 24 games a trial, each trial
on a freshly drawn house seed. Elo is the scorer's BayesElo rating against
the house ladder (random 0, depth-1 594, depth-2 697, depth-4 911, depth-6
1087, depth-8 1235, nodes-32k 1285, nodes-125k 1385, odds levels to 2022).

| trial | engine | W-D-L | Elo | think / 360 s |
|------:|--------|------:|----:|----------------:|
| 2 | 50k nodes, no mobility | 4-16-4 | 1231 | 286 s |
| 4 | 50k nodes, packed entry | 4-16-4 | 1238 | 360 s (1 game lost on time) |
| 5 | 40k nodes, no mobility | 0-20-4 | 1188 | 258 s |
| 6 | 40k nodes + mobility | 5-14-5 | 1249 | 323 s |
| 7 | 35k nodes + mobility, taper 15/25 | 5-15-4 | 1167 | 241 s |
| 8 | **40k nodes + mobility, taper 15/25 (this entry)** | 4-14-6 | 1186 | 276 s |

The entry is roughly even with the house depth-8 engine (1235) and draws
the nodes-32k engine (1285) most games; it plays a game in about 8-12 s of
its 15 s average, with no move over 0.8 s (limit 10 s).

## Reproduce

Unpack the competition kit, start its env server on a practice gauntlet and
run `main.py` with `MAKEFUN_ENV_URL` pointed at it; score the exported
state with the kit's scorer. Move generation is checked against the
standard perft numbers (7, 49, 302, 1469, 7361, 36768) and the move-string
round-trip over 100k+ generated moves.
