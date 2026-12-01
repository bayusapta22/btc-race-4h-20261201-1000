# btc-race-4h-20261201-1000 — hybrid dip-scalp + breakout-core bot (CBBTC/USDC, 1-min bars)

Freshly authored entry for the BTC scalp race. Node 22, TypeScript with
erasable syntax only, stdlib only. The SDK shim is vendored byte-identical
from the kit at `vendor/makefun-bars.ts` (excluded from authorship counts).

## Strategy

Two long-only engines share the $1,000 paper start, both filling at the next
bar's open (4 bps fee + 2 bps slippage + small constant-product impact,
~13–15 bps a round trip on a $100 lot):

1. **Scalp lots (trade-pace engine)** — when the latest close is at least
   30 bps below the highest close of the last 30 bars, buy one $100 lot.
   At most 8 lots open, buys spaced >= 2 bars apart. Each lot exits on its
   own take-profit (+50 bps), stop-loss (−150 bps) or 150-bar timeout,
   whichever fires first.
2. **Breakout core (drift engine)** — when the latest close prints a new
   60-bar high, buy a single $300 core position and ride it with a trailing
   stop (150 bps below the peak since entry), a −200 bps hard stop, or a
   240-bar timeout. The dev window drifts up ~290 bps over 24 h, so riding
   the drift is where the money is; the scalp lots keep the trade count up.

## Why this split

Measured on the kit's frozen 24 h dev window (offline replay with the
harness's exact fill math, before grading):

- Dip-scalp alone is roughly breakeven: 1-minute mean reversion after a dip
  is ~+4 bps over 10 bars against a ~15 bp round trip, so it only survives
  with a long timeout that lets lots ride the drift.
- A breakout core alone makes money but trades ~9 times in 24 h — far too
  rarely for the race guardrail (>= 20 trades per 240 bars).
- Together, offline: **about +$12.60 net PnL, 182 trades, worst 4 h block
  22 trades, max drawdown ~3.0%** — comfortably through the dev gate
  (net PnL > $0) with the trade pace the race guardrail needs.

Neighbouring parameter values (dip 25–40 bp, TP 40–60 bp, timeout
120–180 bars, core $200–$500, trail 100–200 bp) all stay positive on the
dev window,
so the result is a plateau, not a single tuned spike. The design is still
long-biased by construction — as any dev-profitable entry on this window
must be — and the trailing/hard stops cap what a down window can take.

## Parameters (`main.ts`, top of file)

| Parameter | Value | Notes |
|---|---|---|
| `LOOKBACK_BARS` / `DIP_BPS` | 30 / 30 | scalp entry: close this far below the 30-bar high |
| `TAKE_PROFIT_BPS` | 50 | scalp lot exit above its fill price |
| `STOP_LOSS_BPS` | 150 | scalp lot exit below its fill price |
| `TIMEOUT_BARS` | 150 | scalp lot exit at market when this old |
| `MAX_LOTS` / `BUY_COOLDOWN_BARS` | 8 / 2 | max $100 lots open / min bars between buys |
| `CORE_LOOKBACK_BARS` | 60 | core entry: new high over this many bars |
| `CORE_QUOTE_UNITS` | $300 | single core position size |
| `CORE_TRAIL_BPS` | 150 | core trailing stop below peak since entry |
| `CORE_STOP_LOSS_BPS` | 200 | core hard stop below entry |
| `CORE_TIMEOUT_BARS` | 240 | core exit at market when this old |
| `BUY_MAX_SLIPPAGE_BPS` | 150 | buy rejection guard vs latest close |
| `SELL_MAX_SLIPPAGE_BPS` | 250 | sell rejection guard vs latest close |

Deterministic: no clock, environment, network, or randomness. All state
derives from the batches; fills are reconciled by client id (buys tagged
`core` vs `lot`, sells mapped back to their lot or the core); a rejected
sell frees its lot/core to sell again next bar. Buys decided in one reply
are reserved against the same reply's cash and weight room, so the harness
never sees a reply whose buys exceed the cash held.

## Grading (coordinator)

```sh
KIT=/home/hatch/workspace/makefun/btc-race-4h-20261201-1000-kit/btc-race-4h-20261201-1000-kit
REPO=/home/hatch/workspace/makefun/entries/btc-race-4h-20261201-1000
cd "$KIT"
node cli/makefun.mjs grade-local --kit . --bot "$REPO" --driver process
```

`grade-local` runs the bot twice on the dev window; the two action logs
must match byte for byte (determinism). Dev gate: net PnL > $0 on the
frozen 24 h dev window (1,440 bars). Race guardrails: >= 20 trades per
240 bars, max drawdown <= 25%.
