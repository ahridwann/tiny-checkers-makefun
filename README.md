# Tiny Checkers Engine

Deterministic alpha-beta checkers engine in 4 KB of Python: bitboards, PVS + transposition table + killer/history ordering, iterative deepening with a fixed node budget (no clock in search), eval = material + piece-square + mobility + back-rank.

main.py is a zlib+base85 packed payload of the golfed engine source; the unpacker is part of the 4,096-byte budget (see RULES.txt).
