# Tiny Checkers

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/wuyanzu1101/tiny-checkers-01-run-20261201/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/wuyanzu1101/tiny-checkers-01-run-20261201/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A strong 8x8 English draughts (checkers) engine in a single packed
`main.py`, written from scratch for make.fun's
"Build the strongest 8x8 checkers engine in 4 KB of Python" bounty
(`tiny-checkers-01-run-20261201`, $250 in USDC).

`main.py` is the readable source in `source.py` packed with the kit's
`makefun compress` (LZMA stub); the readable source is kept in the
submission bundle so the work can be verified. Python 3.13 standard library
only; it reads, imports, opens and runs no other file.

## How it works

OpenSpiel's dialect of checkers: 32 dark squares, Black first, men step
and capture one square diagonally forward, kings step and jump one square
on all four diagonals, captures are compulsory and must continue with the
same piece, a man reaching the far rank is crowned and the move ends, a
side with no legal move loses, 40 plies without a capture is a draw and
the game is capped at 400 plies.

- **Search** — negamax alpha-beta with a transposition table (capped at
  262,144 entries), killer moves and a history table for ordering, and
  late-move reductions (quiet moves after the first three at depth 3+ are
  searched one ply shallower on a null window, re-searched at full depth
  when they look good). Quiescence searches every forced capture so a
  leaf never has a capture left to make. Iterative deepening with a
  **cumulative** node budget per move: 10,000 nodes plus 600 per piece
  already captured, so the endgame (fewer pieces, faster search) gets
  more nodes. Deterministic: fixed node counts, never a clock, no
  randomness. The search knows the draws (40 quiet plies and the 400-ply
  cap both score 0).
- **Evaluation** — material (man 100, king 150) plus piece-square tables
  (man advance, centre, edge and back-rank terms; king centralisation)
  and a trade term that rewards winning material as pieces come off.
- **Protocol** — talks to the competition environment over HTTP
  (`MAKEFUN_ENV_URL`): starts games, plays the root move, and verifies
  its generated moves against the environment's legal moves, falling back
  to a most-captures-then-crowning heuristic if they ever disagree.

Practice on the kit's ladder (trial-0, three runs of the same engine):
Elo 1116–1222 (mean about 1170), beating the depth-6 house engine
(1087) clearly and drawing regularly with depth-8 (1235).
