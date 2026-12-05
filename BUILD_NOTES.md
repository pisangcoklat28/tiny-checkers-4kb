# Build notes

## Layout

`main.py` (3,761 bytes) is the whole entry: the readable engine
source, zlib-compressed and base85-encoded into a two-line
unpack-and-exec stub. The rules allow a compressed payload;
payload + stub stay under the 4,096-byte cap. The engine
reads no other repository file.

## Design

- **Board**: three Python ints as bitboards (black, white, kings)
  over the env's 32-square indexing. Capture chains are enumerated
  by DFS (a jump that can continue must continue); otherwise quiet
  diagonal steps. Men move and capture forward only, kings one
  square in all four diagonals, crowning ends the move. Perft
  matches the counts: 7/49/302/1469/7361/36768.
- **Search**: negamax alpha-beta with PVS, iterative deepening,
  transposition table (the no-capture counter is keyed coarsely —
  the 40-ply draw cannot bite inside the horizon), killer/history
  ordering, captures by victim value, capture-only
  quiescence (no stand-pat while a capture exists — captures are
  compulsory), shallow futility pruning that never touches
  captures or crowning moves.
- **Evaluation**: material (man 100, king 140) plus formula-built
  piece-square terms — accelerating advancement and file
  centrality for men with a home-rank guard bonus, centrality
  for kings — and a material-lead amplification as the board
  empties.
- **Determinism**: a fixed budget of 20,000 nodes per move; the
  search never reads the clock, so a finalist trial replays move
  for move. The played move is checked against the env's own
  legal-move list.

## Tuning evidence (kit practice trials)

Settled by 50-game self-play A/B matches and ladder trials
under the competition's BayesElo model: king 140 beat
king 240 (+49 Elo) and king 110 (+63); removing the endgame
amplification cost 49. Ladder trials of the shipped build:
1,245 and 1,207 Elo (first build, king 240: 1,177), using
131–183 s of the 360 s clock; worst move 4.1 s of the 10 s cap.
