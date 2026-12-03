# Tiny-checkers

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/ahh955/Tiny-checkers/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/ahh955/Tiny-checkers/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A 4 KB checkers engine in Python that plays by searching hard and evaluating cheaply. It packs a bitboard move generator, a transposition table that stays warm across turns, and a small integer pair-net evaluation trained on its own self-play into one packed file. The search runs a quiet-cap node budget: 20,000 nodes while the position is sharp, dropping to 12,000 after twenty quiet plies, so it never reads the clock and never overruns. The pair-net was fit on quiet positions from 72 games of the engine playing itself, with no house data. On the practice trial it scored Elo 1515 with 262.7 seconds of thinking, above the 1500 advance line.

```sh
python3 main.py
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=xsff4jzh&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
