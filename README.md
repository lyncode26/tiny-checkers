# tiny-checkers

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/lyncode26/tiny-checkers/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/lyncode26/tiny-checkers/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A checkers engine in 4 KB of Python for the make.fun competition
[tiny-checkers-01-run-20261201](https://make.fun/bounty/tiny-checkers-01-run-20261201)
(English draughts, 8x8, OpenSpiel rules).

`main.py` is the whole engine: it unpacks and runs an LZMA-compressed
program that plays every game of the gauntlet through the env at
`MAKEFUN_ENV_URL`. Inside is a bitboard move generator (compulsory
captures, multi-jumps, crowning ends the move), a negamax alpha-beta
search with a transposition table, capture extensions, iterative
deepening under a fixed node budget (never a clock, so replays match),
the 40-ply no-capture draw rule, and a material + piece-square
evaluation with an endgame king bonus and a trade term.

Local practice trial (kit trial-0, house ladder): 7 won, 11 drawn,
6 lost — Elo 1172 by the kit's own scorer, using 241 of the 360
seconds of trial clock.
