# tiny-checkers-01

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

Deterministic 36-bit ghost-square bitboard English draughts engine in 4,082 bytes of Python 3.13 (stdlib only): PVS alpha-beta with depth-preferred cross-NC transposition table, aspiration windows, killers, history, LMR, RFP, IIR, single-reply capture extensions, tapered 9-bit chunk PST evaluation, Oreo/Bridge/defended-men/king-mobility/runaway/mop-up/40-ply draw scaling, and exact 40-ply 2Kv1K retrograde endgame tablebase.

## Run it

```sh
python3 -P -s main.py
```
