# Tiny Checkers 32-Bit Bitboard Engine

A deterministic 8x8 English draughts (checkers) engine written from scratch in Python 3.13 standard library, packed to <= 4,096 bytes for `tiny-checkers-01-run-20261201`.

## Architecture
- 32-bit SWAR bitboard representation (`bm`, `wm`, `K`) with zero-allocation bit-shift move generation
- Negamax alpha-beta with PVS, Iterative Deepening, Aspiration Windows, Transposition Table, Quiescence Search (forced captures), Killer/History heuristics, Null-Window/LMR/RFP/LMP pruning
- Rich positional evaluation: material, PST, back-rank guards, mobility, centralization, passed/runaway men, king endgame opposition & centralization, trade-down bonus
- Fixed deterministic node budget per move (no clock dependence, 100% replay-deterministic)
