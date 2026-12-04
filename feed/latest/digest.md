# Feed digest — 2026-12-04T21:24:46Z

**Desk grade: RE_ANCHOR** (schema v1, run `20261204T212446Z`)

> Feed is corroboration. The live broker print remains primary truth (playbook §2b).

## XAUUSD — RE_ANCHOR
- price: **3784.6699** (STALE) as-of 2026-12-04T21:24:45Z
- session: O 3759.1001 H 3814.3 L 3653.6001 · gap -11.7998
- prior: H 3803.6001 L 3662.8999 C 3770.8999
- basis: bars (`yahoo:GC=F:1d`) run +24.6301 (+65.1 bps) vs anchor
- ATR14: 117.2207 pts (3.077%) · RSI14: 49.3
- EMA: bearish stack (9<20<50)
- MACD: bullish (hist 22.0524)
- VWAP (UTC day): 3730.3083 — price above
- ⚠ spot metals/FX closed — closed Friday 21:00 UTC
- ⚠ FALLBACK: bars are GC=F futures ~156 bps above spot. ATR/RSI/MACD transfer across the basis; bar-derived LEVELS do not — do not read them as spot levels

## NAS100 — RE_ANCHOR
- price: **26895.387** (STALE) as-of 2026-12-04T21:24:47Z
- session: O 27119.582 H 27274.0918 L 26791.5352 · gap -491.4082
- prior: H 27747.0801 L 27260.3398 C 27610.9902
- basis: bars (`yahoo:^NDX:1d`) run -0.0003 (-0.0 bps) vs anchor
- ATR14: 760.6632 pts (2.828%) · RSI14: 45.19
- EMA: bearish stack (9<20<50)
- MACD: bullish (hist 160.9429)
- VWAP (session): 27003.696 — price below
- OR15: 27119.3789–27267.0938
- ⚠ US equities closed — outside 13:30–20:00 UTC (now 21:24)

## BTCUSD — MAP_ONLY
- price: **48194.75** (SINGLE) as-of 2026-12-04T21:24:47Z

## Data gaps

- `XAUUSD` **quote** — mt5:XAUUSDm:tick is 181467 min old — excluded from anchor
- `XAUUSD` **quote[2]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **daily bars[0]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **price_freshness** — spot metals/FX closed — closed Friday 21:00 UTC
- `XAUUSD` **proxy check** — https://api.binance.com/api/v3/ticker/price?symbol=XAUTUSDT -> HTTP 451
- `XAUUSD` **opening_range_15m** — no session open to anchor to (utc_day)
- `NAS100` **quote** — mt5:USTECm:tick is 181470 min old — excluded from anchor
- `NAS100` **price_freshness** — US equities closed — outside 13:30–20:00 UTC (now 21:24)
- `BTCUSD` **quote[0]** — https://api.binance.com/api/v3/ticker/price?symbol=BTCUSDT -> HTTP 451
- `BTCUSD` **quote** — mt5:BTCUSDm:tick is 179359 min old — excluded from anchor
- `BTCUSD` **daily bars[0]** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=1d&limit=200 -> HTTP 451
- `BTCUSD` **intraday bars** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=5m&limit=288 -> HTTP 451
- `BTCUSD` **session** — no daily bars — levels and indicators unavailable
- `BTCUSD` **vwap** — no intraday source — VWAP and OR unavailable

## Warnings

- XAUUSD: primary bar source failed, using fallback yahoo:GC=F:1d
