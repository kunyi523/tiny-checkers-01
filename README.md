# Tiny Checkers Engine

A deterministic alpha-beta checkers engine in at most 4 KB of Python.
Bitboard move generation, transposition table, capture quiescence,
iterative deepening under a fixed node budget (never a clock).

Run via the make.fun env at MAKEFUN_ENV_URL: POST /game serves each
game, POST /move plays the chosen move, until the env answers done.
