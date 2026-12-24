# Feed digest — 2026-12-24T00:22:08Z

**Desk grade: RE_ANCHOR** (schema v1, run `20261224T002208Z`)

> Feed is corroboration. The live broker print remains primary truth (playbook §2b).

## XAUUSD — MAP_ONLY
- price: **3617.99** (SINGLE) as-of 2026-12-24T00:21:39Z
- session: O 3641.6001 H 3644.3 L 3631.0 · gap +34.3
- prior: H 3646.3999 L 3583.8999 C 3607.3
- basis: bars (`yahoo:GC=F:1d`) run +15.4099 (+42.6 bps) vs anchor
- ATR14: 98.2906 pts (2.705%) · RSI14: 41.63
- EMA: bearish stack (9<20<50)
- MACD: bullish (hist 1.0958)
- VWAP (UTC day): 3633.9628 — price below
- ⚠ FALLBACK: bars are GC=F futures ~156 bps above spot. ATR/RSI/MACD transfer across the basis; bar-derived LEVELS do not — do not read them as spot levels

## NAS100 — RE_ANCHOR
- price: **27865.043** (STALE) as-of 2026-12-23T21:00:00Z
- session: O 27488.5918 H 27879.9102 L 27413.8242 · gap -409.3281
- prior: H 28038.5996 L 27682.3105 C 27897.9199
- ATR14: 681.2974 pts (2.445%) · RSI14: 56.17
- EMA: mixed / no clean stack
- MACD: bullish (hist 247.8946)
- VWAP (session): 27664.0351 — price above
- OR15: 27421.3164–27677.0312
- ⚠ US equities closed — outside 13:30–20:00 UTC (now 00:22)

## BTCUSD — MAP_ONLY
- price: **47047.96** (SINGLE) as-of 2026-12-24T00:22:09Z

## Data gaps

- `XAUUSD` **quote** — mt5:XAUUSDm:tick is 209004 min old — excluded from anchor
- `XAUUSD` **quote[2]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **daily bars[0]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **proxy check** — https://api.binance.com/api/v3/ticker/price?symbol=XAUTUSDT -> HTTP 451
- `XAUUSD` **opening_range_15m** — no session open to anchor to (utc_day)
- `NAS100` **quote** — mt5:USTECm:tick is 209007 min old — excluded from anchor
- `NAS100` **quote** — cnbc:NDX:quote is 126 min old — excluded from anchor
- `NAS100` **price_freshness** — US equities closed — outside 13:30–20:00 UTC (now 00:22)
- `BTCUSD` **quote[0]** — https://api.binance.com/api/v3/ticker/price?symbol=BTCUSDT -> HTTP 451
- `BTCUSD` **quote** — mt5:BTCUSDm:tick is 206896 min old — excluded from anchor
- `BTCUSD` **daily bars[0]** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=1d&limit=200 -> HTTP 451
- `BTCUSD` **intraday bars** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=5m&limit=288 -> HTTP 451
- `BTCUSD` **session** — no daily bars — levels and indicators unavailable
- `BTCUSD` **vwap** — no intraday source — VWAP and OR unavailable

## Warnings

- XAUUSD: primary bar source failed, using fallback yahoo:GC=F:1d
