# Feed digest — 2026-12-22T13:24:34Z

**Desk grade: RE_ANCHOR** (schema v1, run `20261222T132434Z`)

> Feed is corroboration. The live broker print remains primary truth (playbook §2b).

## XAUUSD — MAP_ONLY
- price: **3577.74** (SINGLE) as-of 2026-12-22T13:24:06Z
- session: O 3635.6001 H 3646.3999 L 3583.8999 · gap -0.2998
- prior: H 3708.0 L 3628.8 C 3635.8999
- basis: bars (`yahoo:GC=F:1d`) run +14.1599 (+39.6 bps) vs anchor
- ATR14: 103.0053 pts (2.868%) · RSI14: 38.53
- EMA: bearish stack (9<20<50)
- MACD: bullish (hist 0.8034)
- VWAP (UTC day): 3613.9375 — price below
- ⚠ FALLBACK: bars are GC=F futures ~156 bps above spot. ATR/RSI/MACD transfer across the basis; bar-derived LEVELS do not — do not read them as spot levels

## NAS100 — RE_ANCHOR
- price: **27897.916** (STALE) as-of 2026-12-21T21:00:00Z
- session: O 27916.1699 H 28038.5996 L 27682.3105 · gap +89.4102
- prior: H 27838.7891 L 27245.5293 C 27826.7598
- ATR14: 696.4746 pts (2.497%) · RSI14: 56.47
- EMA: mixed / no clean stack
- MACD: bullish (hist 225.9298)
- VWAP (session): 27791.0831 — price above
- OR15: 27828.3613–28036.4668
- ⚠ US equities closed — outside 13:30–20:00 UTC (now 13:24)

## BTCUSD — MAP_ONLY
- price: **45128.28** (SINGLE) as-of 2026-12-22T13:24:35Z

## Data gaps

- `XAUUSD` **quote** — mt5:XAUUSDm:tick is 206907 min old — excluded from anchor
- `XAUUSD` **quote[2]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **daily bars[0]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **proxy check** — https://api.binance.com/api/v3/ticker/price?symbol=XAUTUSDT -> HTTP 451
- `XAUUSD` **opening_range_15m** — no session open to anchor to (utc_day)
- `NAS100` **quote** — mt5:USTECm:tick is 206910 min old — excluded from anchor
- `NAS100` **quote** — cnbc:NDX:quote is 1045 min old — excluded from anchor
- `NAS100` **price_freshness** — US equities closed — outside 13:30–20:00 UTC (now 13:24)
- `BTCUSD` **quote[0]** — https://api.binance.com/api/v3/ticker/price?symbol=BTCUSDT -> HTTP 451
- `BTCUSD` **quote** — mt5:BTCUSDm:tick is 204799 min old — excluded from anchor
- `BTCUSD` **daily bars[0]** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=1d&limit=200 -> HTTP 451
- `BTCUSD` **intraday bars** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=5m&limit=288 -> HTTP 451
- `BTCUSD` **session** — no daily bars — levels and indicators unavailable
- `BTCUSD` **vwap** — no intraday source — VWAP and OR unavailable

## Warnings

- XAUUSD: primary bar source failed, using fallback yahoo:GC=F:1d
