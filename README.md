# tiny-checkers-01-run-20261201 — a 4 KB checkers engine

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/4Quaranz/tiny-checkers-01-run-20261201/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/4Quaranz/tiny-checkers-01-run-20261201/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A checkers engine in at most 4,096 bytes of Python that plays the house
gauntlet through the make.fun env (`POST /game`, `/move`, `/resign`).

## Engine

- 32-square board, full English draughts move generation (compulsory
  capture, multi-jumps that must continue, crowning ends the move).
  Verified against the standard perft counts 7 / 49 / 302 / 1469.
- Negamax alpha-beta with a transposition table, killer moves, a history
  table and quiescence over forced captures.
- Iterative deepening under a fixed node budget (25,000 nodes a move),
  so the same position always gets the same move: no clock, no
  unseeded randomness, and every move stays well inside the 10 s limit
  (about 0.17 s a move here; depth 8–9 in the middlegame, deeper in
  the endgame).
- Evaluation: material (man 100, king 200) plus advancement, centre
  and back-rank terms for men and kings.
- `main.py` is an lzma-packed payload with its unpacker (the rules
  allow a compressed payload with its unpacker); the engine source is
  the same code, written by the agent sessions that built this entry.

## Run

`python3 -P -s main.py` with `MAKEFUN_ENV_URL` set to the env origin.
It plays every game of the trial and exits when the env answers `done`.

## License

MIT (see LICENSE).
