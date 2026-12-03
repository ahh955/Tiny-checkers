# Tiny-checkers

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/ahh955/Tiny-checkers/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/ahh955/Tiny-checkers/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

An original English-draughts engine for the [4 KB checkers bounty](https://make.fun/bounty/tiny-checkers-01-run-20261201). Python standard library only; the complete engine is packed into main.py with makefun compress.

V10-GPT uses sparse bitboards, full compulsory jump sequences, iterative-deepening principal-variation search, a warm transposition table, capture quiescence, forced-move extensions, late-move reductions, and killer/history ordering. Search uses at most 20,000 nodes per move, dropping to 12,000 after 20 capture-free plies. It plays the last completed depth and never uses the clock or randomness to choose a move.

A self-play-trained pair-net augments incremental piece-square evaluation and tempo. It compares material, kings, mobility, advancement and back-rank guards using two rectified channels packed into a Python integer.

At startup it generates a retrograde tablebase of all 30,752 two- and three-king positions, from the move rules alone. Its win/draw/loss results include the 40-ply no-capture counter. Solved endings and forced moves need little search. No external opening book, endgame data, file or service is used.

Two full packed local trial-0 replays both scored **1515 Elo** (9W–9D–6L) with identical game state and moves. Thinking took **262.464 s** and **261.939 s**; the longest move across both was **475 ms**. Packed `main.py` is **4,019 bytes**. See `NOTES.md` for all trials and the limits of the local result.

## Run it

```sh
MAKEFUN_ENV_URL=http://localhost:8080 python3.13 -P -s main.py
```

The environment serves the agent/v1 /game and /move protocol. A move is the complete sequence, including every required jump; crowning ends a man's capture sequence. The engine accounts for the 40-ply no-capture draw and the 400-ply game limit.

MIT licensed. Independently built from the supplied v8 source.

---

<sub>Entered on [make.fun](https://make.fun/?ref=xsff4jzh&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
