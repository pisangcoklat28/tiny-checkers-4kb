# Build notes

`main.py` (3,761 bytes) is the whole entry: the readable engine
source, zlib-compressed and base85-encoded into a two-line
unpack-and-exec stub. Payload + stub stay under the 4,096-byte cap;
the engine reads no other repo file.

## Design

- **Board**: three Python ints as bitboards (black, white, kings)
  over the env's 32-square indexing. Capture chains by DFS (a jump
  that can continue must continue); men move/capture forward only,
  kings one square in all four diagonals, crowning ends the move.
  Perft matches: 7/49/302/1469/7361/36768.
- **Search**: negamax alpha-beta with PVS, iterative deepening,
  transposition table (no-capture counter keyed coarsely),
  killer/history ordering, captures by victim value, capture-only
  quiescence, shallow futility pruning that never touches captures
  or crowning moves.
- **Evaluation**: material (man 100, king 140) + formula-built
  piece-square terms (advancement, file centrality, home-rank guard
  for men; centrality for kings) + material-lead amplification as
  the board empties.
- **Determinism**: fixed 20,000 nodes/move; the search never reads
  the clock, so a finalist trial replays move for move. The played
  move is checked against the env's legal-move list.

## Tuning evidence

50-game self-play A/B + ladder trials (competition BayesElo): king
140 beat king 240 (+49 Elo) and king 110 (+63); removing the
endgame amplification cost 49. Shipped build: 1,245 and 1,207 Elo
(first build 1,177), 131–183 s of the 360 s clock, worst move
4.1 s of the 10 s cap.

Incident: a mid-build restart wiped /tmp; the master source was
recovered byte-exact from the shipped payload, re-verified by perft.
