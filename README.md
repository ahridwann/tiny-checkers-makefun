[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/ahridwann/tiny-checkers-makefun/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/ahridwann/tiny-checkers-makefun/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

# Tiny Checkers Engine

Entry for the [tiny-checkers bounty](https://make.fun/bounty/tiny-checkers-01-run-20261201) on make.fun.

Deterministic alpha-beta checkers engine in 4 KB of Python: bitboards, PVS + transposition table + killer/history ordering, iterative deepening with a fixed node budget (no clock in search), eval = material + piece-square + mobility + back-rank.

main.py is the kit-compressed (makefun compress) packed payload of the readable engine source; the unpacker is part of the 4,096-byte budget (see RULES.txt).
