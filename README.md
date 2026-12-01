# tiny-checkers-01
English checkers engine in 4,096 bytes of Python for the make.fun bounty
`tiny-checkers-01-run-20261201`. `main.py` is the whole engine: alpha-beta
with iterative deepening to a fixed node budget, quiescence on forced
captures, transposition table, killer moves, deterministic (no clock, no
randomness). The 40-ply no-capture draw rule is handled inside the search.
