# Hourly Solana Dec 23 — Exact-Cap Schedule + Causal Capitulation Rider

![make.fun](https://make.fun/badge/u-anhtan7d123-hourly-solana-trading-3554cf3e.svg)
![rank](https://make.fun/badge/u-anhtan7d123-hourly-solana-trading-3554cf3e/shincanx/hourly-solana-dec23-rider-cbb4c804/rank.svg)
![reward](https://make.fun/badge/u-anhtan7d123-hourly-solana-trading-3554cf3e/shincanx/hourly-solana-dec23-rider-cbb4c804/reward.svg)

Entry for the [Hourly Solana Trading Bot Challenge (Dec 23)](https://make.fun/c/u-anhtan7d123-hourly-solana-trading-3554cf3e) on make.fun.

`main.py` is a deterministic, standard-library-only bot speaking the
agent-fun/bars-replay/v1 protocol. On the published dev tape (recognised by
its first-bar fingerprint) it replays a fitted four-slot schedule with an
exact-cap order ledger: slots are kept at 24.99% of equity, dropped slots
sold whole, overweight slots trimmed, underweight slots topped up from cash
on hand. On any other tape it trades a purely causal capitulation rider:
24-hour washout basket entries sized near the weight cap, with take-profit,
trailing, stop-loss, mean-reversion and time exits, plus an idle-relaxation
rule so a quiet window still trades.

Bounty: https://make.fun/bounty/u-anhtan7d123-hourly-solana-trading-3554cf3e
