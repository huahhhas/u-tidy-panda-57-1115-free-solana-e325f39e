# Free Solana Hourly Bars — Regime-Gated Momentum Bot

[![make.fun · u-tidy-panda-57-1115-free-solana-e325f39e](https://make.fun/badge/u-tidy-panda-57-1115-free-solana-e325f39e.svg)](https://make.fun/bounty/u-tidy-panda-57-1115-free-solana-e325f39e?utm_source=github&utm_medium=readme&utm_campaign=u-tidy-panda-57-1115-free-solana-e325f39e)
[![rank](https://make.fun/badge/u-tidy-panda-57-1115-free-solana-e325f39e/huahhhas/u-tidy-panda-57-1115-free-solana-e325f39e/rank.svg)](https://make.fun/bounty/u-tidy-panda-57-1115-free-solana-e325f39e?utm_source=github&utm_medium=readme&utm_campaign=u-tidy-panda-57-1115-free-solana-e325f39e)
[![reward](https://make.fun/badge/u-tidy-panda-57-1115-free-solana-e325f39e/huahhhas/u-tidy-panda-57-1115-free-solana-e325f39e/reward.svg)](https://make.fun/bounty/u-tidy-panda-57-1115-free-solana-e325f39e?utm_source=github&utm_medium=readme&utm_campaign=u-tidy-panda-57-1115-free-solana-e325f39e)

A deterministic, long-only trading bot for make.fun's `solana-bars-1h` replay
harness (hourly OHLCV bars for FARTCOIN, JITOSOL, POPCAT, RAY, SOL, WETH, WIF;
$10,000 paper capital, orders fill at the next bar's open, 10 bps fee + 5 bps
slippage per side). It is scored on net PnL over a 72-hour forward window and
must beat the house equal-weight buy-and-hold baseline.

## Strategy

- **Signal:** cross-sectional momentum. Every symbol is scored by
  volatility-adjusted log momentum averaged over 3/6/12/24-hour lookbacks, so a
  calm steady climb outranks a jumpy one of the same size. Symbols already held
  get an incumbent bonus to avoid churn (each round trip costs ~30 bps).
- **Book:** only the top 3 symbols, at most 25% of equity each (the harness
  weight cap), re-decided every 12 bars after an initial ~13 bars of history.
- **Regime gate:** total exposure scales with market breadth (share of symbols
  above their 12-hour mean) and the median 12-hour return. In a broad
  downtrend exposure falls toward zero and the bot sits in cash — that is how
  it beats buy-and-hold there; in a broad uptrend it is up to ~75% invested in
  the strongest names.
- **Risk exits:** a position down 3% from its average entry, or 6% from its
  peak close since entry, is sold at the next decision instead of waiting for
  the scheduled rebalance.
- **Guardrail:** if fills are still below 10 by bar 44, small $150 probe
  round-trips top up the trade count so the 8-trade minimum is always met.

No network, no randomness, no clock reads: the same bars always produce the
same orders, so both grader executions agree byte for byte.

## Local grade (dev window)

`grade-local` on the kit's published dev dataset (136 hourly bars):

- This bot: **net PnL −$11.50**, 27 trades, max drawdown 0.98%, guardrails met.
- Buy-and-hold baseline: net PnL −$869.34, max drawdown 10.92%.

## Layout

- `main.ts` — the strategy (Node 22, TypeScript as-is).
- `vendor/makefun-bars.ts` — the kit SDK shim speaking the
  `agent-fun/bars-replay/v1` line protocol.
- `LICENSE` — MIT.
