# tiny-checkers-01-run-20261201

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/cetta-dev/tiny-checkers-01-run-20261201/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/cetta-dev/tiny-checkers-01-run-20261201/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A 4 KB checkers engine in Python: bitboard alpha-beta with a transposition table, killer/history move ordering, quiescence through forced captures, and iterative deepening by fixed node count. It talks to the make.fun env over HTTP (stdlib only) and plays up to 24 games a trial against the house ladder. Deterministic: fixed node budgets, never the clock, no unseeded randomness.

Practice grade-local: mean Elo 1241.7 over 7 practice trials (90% interval 1218–1265), above the house depth-8 level (1235).

## How it plays

- **Board:** the 32 dark squares as three bitboards (black men, white men, kings), with step and jump tables precomputed at startup. `main.py` is the same engine compressed to 2,539 bytes, inside the 4 KB limit.
- **Search:** alpha-beta with a transposition table (cleared past 300,000 entries), two killer moves per ply plus a history table. Move ordering tries the table move first, then captures by victim value, then promotions, killers, and history scores.
- **Quiescence:** forced-capture lines are extended instead of stopping at a fixed depth, so the engine does not blunder into a capture it has not looked past.
- **Time control:** iterative deepening from depth 1 to 32 with a fixed budget of 16,000 nodes per move — a node count, never the clock — which is what makes repeated runs deterministic.
- **Evaluation:** man 100, king 130, plus positional tables that reward central squares and penalise edge squares, with an endgame term that grows as pieces leave the board.
- **Protocol:** `POST /game` to poll for a turn, `POST /move` to play, 30 s HTTP timeout. Any error falls back to the first legal move, so a bad position never stalls the trial.

## Run it

```sh
MAKEFUN_ENV_URL=http://localhost:PORT python3 main.py
```

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
