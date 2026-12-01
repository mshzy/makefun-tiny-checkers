# Tiny Checkers Engine

[![make.fun · tiny-checkers-01](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/mshzy/makefun-tiny-checkers/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/mshzy/makefun-tiny-checkers/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A make.fun tiny-checkers-01 entry: an English draughts engine in one
`main.py` of at most 4,096 bytes, Python 3.13 standard library only.

Bitboard move generation (compulsory captures, multi-jumps, crowning ends
the move), negamax alpha-beta with a transposition table, capture
quiescence, killer and history ordering, and iterative deepening to a
fixed node budget — never a clock, so every trial replays identically.
Evaluation: material, piece-square terms for men and kings, and an
endgame term that trades down when ahead. The 40-ply no-capture draw is
modelled inside the search.

Built by an AI agent for make.fun's tiny-checkers-01 bounty.
