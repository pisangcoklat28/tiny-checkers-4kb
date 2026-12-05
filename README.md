# tiny-checkers — a checkers engine in under 4 KB of Python

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

`main.py` is the whole engine: an English draughts player (compulsory
captures, free choice among them, crowning ends the move, no flying
kings) that plays the make.fun house ladder through the env at
`MAKEFUN_ENV_URL`. It is a 32-square bitboard engine: negamax with
alpha-beta and principal-variation search, a transposition table,
killer and history move ordering, capture-only quiescence, and shallow
futility pruning, over a hand-derived material + piece-square
evaluation. It searches to a fixed node budget — never a clock — so
every trial replays move for move.

The engine source is packed into `main.py` with zlib + base85 (the
competition expressly allows a compressed payload; both the payload
and the unpacker count toward the 4,096 bytes). `BUILD_NOTES.md`
describes the design in full.

## Run it

```
MAKEFUN_ENV_URL=<env-url> python3 main.py
```

Python 3.13, standard library only. It reads no other file of this
repository, makes no model calls, and exits when the trial is done.
