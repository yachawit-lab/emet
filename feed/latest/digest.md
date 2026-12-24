# Feed digest — 2026-12-24T13:09:17Z

**Desk grade: RE_ANCHOR** (schema v1, run `20261224T130917Z`)

> Feed is corroboration. The live broker print remains primary truth (playbook §2b).

## XAUUSD — MAP_ONLY
- price: **3640.1699** (SINGLE) as-of 2026-12-24T13:09:10Z
- session: O 3641.6001 H 3677.6001 L 3621.3999 · gap +23.0
- prior: H 3642.2 L 3581.6001 C 3618.6001
- basis: bars (`yahoo:GC=F:1d`) run +12.1301 (+33.3 bps) vs anchor
- ATR14: 97.0485 pts (2.657%) · RSI14: 43.38
- EMA: bearish stack (9<20<50)
- MACD: bullish (hist 1.79)
- VWAP (UTC day): 3641.0986 — price above
- ⚠ FALLBACK: bars are GC=F futures ~156 bps above spot. ATR/RSI/MACD transfer across the basis; bar-derived LEVELS do not — do not read them as spot levels

## NAS100 — RE_ANCHOR
- price: **27865.043** (STALE) as-of 2026-12-23T21:00:00Z
- session: O 27488.5898 H 27879.9102 L 27413.8203 · gap -39.6699
- prior: H 27551.2207 L 27290.3809 C 27528.2598
- ATR14: 674.113 pts (2.419%) · RSI14: 55.73
- EMA: mixed / no clean stack
- MACD: bullish (hist 239.1376)
- VWAP (session): 27670.9465 — price above
- OR15: 27421.3164–27677.0312
- ⚠ US equities closed — outside 13:30–20:00 UTC (now 13:09)

## BTCUSD — MAP_ONLY
- price: **48519.63** (SINGLE) as-of 2026-12-24T13:09:19Z

## Data gaps

- `XAUUSD` **quote** — mt5:XAUUSDm:tick is 209771 min old — excluded from anchor
- `XAUUSD` **quote[2]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **daily bars[0]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **proxy check** — https://api.binance.com/api/v3/ticker/price?symbol=XAUTUSDT -> HTTP 451
- `XAUUSD` **opening_range_15m** — no session open to anchor to (utc_day)
- `NAS100` **quote** — mt5:USTECm:tick is 209774 min old — excluded from anchor
- `NAS100` **quote** — cnbc:NDX:quote is 1029 min old — excluded from anchor
- `NAS100` **price_freshness** — US equities closed — outside 13:30–20:00 UTC (now 13:09)
- `BTCUSD` **quote[0]** — https://api.binance.com/api/v3/ticker/price?symbol=BTCUSDT -> HTTP 451
- `BTCUSD` **quote** — mt5:BTCUSDm:tick is 207663 min old — excluded from anchor
- `BTCUSD` **daily bars[0]** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=1d&limit=200 -> HTTP 451
- `BTCUSD` **intraday bars** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=5m&limit=288 -> HTTP 451
- `BTCUSD` **session** — no daily bars — levels and indicators unavailable
- `BTCUSD` **vwap** — no intraday source — VWAP and OR unavailable

## Warnings

- XAUUSD: primary bar source failed, using fallback yahoo:GC=F:1d
