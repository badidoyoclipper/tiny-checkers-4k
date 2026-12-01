# Tiny Checkers — a 4 KB English draughts engine

![make.fun competition](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)
![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/badidoyoclipper/tiny-checkers-4k/rank.svg)
![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/badidoyoclipper/tiny-checkers-4k/reward.svg)

An English draughts (8x8 checkers, OpenSpiel dialect) engine in a single
`main.py` of at most 4,096 bytes, written for the
[tiny-checkers-01 competition on make.fun](https://make.fun/competitions/tiny-checkers-01-run-20261201).

## How it plays

- Bitboard board over the 32 dark squares; move generation with compulsory
  captures and full multi-jump sequences (a packed move is start, landing
  and the captured mask; the jump path is reconstructed when played).
- Negamax alpha-beta with a transposition table, PVS, late-move reductions
  for late quiet moves, killer and history ordering, and a capture
  extension so a leaf is never a position with a capture pending.
- Iterative deepening under a fixed node budget (17,500 nodes a move) with
  an aspiration window at the root — no wall clock anywhere, so a replay
  plays the same moves.
- Incremental evaluation: material (man 100, king 160), piece-square terms
  for men and kings, and a trade term that grows as pieces come off.

Local practice trials against the house ladder (the kit's own env and
scorer) rated the engine 1377 and 1303 Elo on the first two practice
instances, and the packed `main.py` itself 1310 Elo on a repeat of the
first instance — around the ladder's nodes-125k rung (1385), well above
the depth-8 rung (1235). Total thinking time stayed near 260 of the
360 seconds the trial clock allows.

## Layout

- `main.py` — the whole engine (an LZMA-packed payload plus its unpacker;
  the readable source is uploaded with the submission transcripts).
- `LICENSE` — MIT.
