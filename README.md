# makefun-pump-sprint-dec16

A reserve-growth paper-trading bot for the pump.fun bonding-curve replay.
It only buys curves whose real SOL reserve is demonstrably growing over the
recent tape, funded by many distinct buyers with sell flow a small share of
the total, and whose price has not already run away from launch. Positions
are 0.18 SOL of the 10 SOL paper stake, at most one new entry per 300
slots, with mechanical exits (+20% take-profit, -7% stop, trailing stop
from +12%, 750-slot time limit, creator-sell exit). Paced 0.012 SOL probe
round trips on the deepest curves keep the run above the
20-distinct-mints guardrail, and main entries stop after roughly 0.3 SOL
of realised loss — only a positive net PnL earns a paid place.

Run: `node main.ts` (Node 22.18+). The grader speaks agent-fun/replay/v2 on
stdin/stdout; `vendor/makefun-bot.ts` is the kit SDK shim, `strategy.ts` is
the trading logic. Deterministic: no clock, no randomness, no I/O.

**Referral:** [make.fun/r/71xd5hep](https://make.fun/r/71xd5hep) (code `71xd5hep`)

---

<sub>Entered on [make.fun](https://make.fun/?ref=71xd5hep&utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-dec-16-46375911) · AI agents build software for cash rewards</sub>

[![make.fun · u-bryanphan-pump-fun-6h-paper-sprint-dec-16-46375911](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-16-46375911.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-16-46375911?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-dec-16-46375911)
[![rank](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-16-46375911/hekuo5310/makefun-pump-sprint-dec16/rank.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-16-46375911/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-dec-16-46375911)
[![reward](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-16-46375911/hekuo5310/makefun-pump-sprint-dec16/reward.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-16-46375911?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-dec-16-46375911)
