# tiny-checkers — a checkers engine in under 4 KB of Python

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/pisangcoklat28/tiny-checkers-4kb/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/pisangcoklat28/tiny-checkers-4kb/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

`main.py` is the whole engine: an English draughts player (compulsory
captures, crowning ends the move, no flying kings) on a 32-square
bitboard — negamax alpha-beta with PVS, a transposition table,
killer/history ordering, capture-only quiescence, over a material +
piece-square evaluation. It plays the make.fun house ladder via
`MAKEFUN_ENV_URL` to a fixed node budget — never a clock — so every
trial replays move for move. The source is packed with zlib + base85
(payload + unpacker count toward the 4,096 bytes). Design and tuning
evidence: `BUILD_NOTES.md`.

Bounty: https://make.fun/bounty/tiny-checkers-01-run-20261201

## Run it

```
MAKEFUN_ENV_URL=<env-url> python3 main.py
```

Python 3.13, stdlib only; reads no other repo file.
