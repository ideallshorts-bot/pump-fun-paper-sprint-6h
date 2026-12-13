# Pump.fun Paper Sprint — Dip Reversion, Spread Wider

[![make.fun competition](https://make.fun/badge/u-hamsyh-pump-fun-paper-sprint-sharpest-6h-67e30dbe.svg)](https://make.fun/bounty/u-hamsyh-pump-fun-paper-sprint-sharpest-6h-67e30dbe)
[![rank](https://make.fun/badge/u-hamsyh-pump-fun-paper-sprint-sharpest-6h-67e30dbe/ideallshorts-bot/pump-fun-paper-sprint-6h/rank.svg)](https://make.fun/bounty/u-hamsyh-pump-fun-paper-sprint-sharpest-6h-67e30dbe)
[![reward](https://make.fun/badge/u-hamsyh-pump-fun-paper-sprint-sharpest-6h-67e30dbe/ideallshorts-bot/pump-fun-paper-sprint-6h/reward.svg)](https://make.fun/bounty/u-hamsyh-pump-fun-paper-sprint-sharpest-6h-67e30dbe)

Entry for [Pump.fun Paper Sprint: Sharpest 6h Trader Wins](https://make.fun/bounty/u-hamsyh-pump-fun-paper-sprint-sharpest-6h-67e30dbe) on [make.fun](https://make.fun): a paper-trading bot that starts with 10 SOL and trades pump.fun bonding curves on a replay of chain data, ranked on net PnL after fees.

## Strategy

The dev window showed this market mean-reverts: chasing strength and sniping fresh launches both lost money, while buying dips on deep curves had fat positive tails. The previous edition's weakness was concentration — most of its gains came from three coins and its rebuilt-window stress median was negative — so this edition trades the same setup smaller and wider:

- **Dip entries** on deep curves (real reserves at least 25 SOL) that have fallen 22–42% from their 2000-slot high, with buyers stepping back in, no whale sell in the last 10 ticks, and price already bounced at least 2% off its 10-tick low — buying the turn, not the falling knife.
- **Sizing**: a 0.3 SOL first clip (still capped by the 1%-of-reserve order limit), a capped cost per coin, pyramiding only into clear strength (liquidation value well above cost, no pullback from peak), and exactly one dip entry per coin — dev sweeps showed re-entries after a stop-out were persistent losers. Total cost at risk is capped well under the 50% drawdown guardrail.
- **Exits**: stop-loss and take-profit against cost, a trailing stop from peak liquidation value, a hard holding-time limit, and an immediate exit — plus a blacklist — when the coin's creator sells.
- **Guardrail probes**: 0.0125 SOL round trips on the most liquid curves, paced by event block time across the six-hour window, so the bot clears round trips of at least 0.01 SOL on well over 20 distinct coins with time to spare.

Caps respected: at most 5 open positions, every buy at most 97% of the 1%-of-real-reserve per-batch order cap. The bot is deterministic — no clock, no randomness, score ties broken by mint.

## Layout

- `main.ts` — the whole strategy; all tunables live in one `CFG` block.
- `vendor/makefun-bot.ts` — the make.fun replay SDK, vendored unchanged.
- Runs on Node 22.18+ with nothing to install: `node main.ts` speaks the `agent-fun/replay/v2` protocol on stdin/stdout.

## License

MIT — see [LICENSE](LICENSE).
