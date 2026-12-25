# Feed digest — 2026-12-25T23:59:25Z

**Desk grade: RE_ANCHOR** (schema v1, run `20261225T235925Z`)

> Feed is corroboration. The live broker print remains primary truth (playbook §2b).

## XAUUSD — RE_ANCHOR
- price: **3636.99** (STALE) as-of 2026-12-25T23:59:13Z
- session: O 3641.6001 H 3677.6001 L 3621.3999 · gap +23.0
- prior: H 3642.2 L 3581.6001 C 3618.6001
- basis: bars (`yahoo:GC=F:1d`) run +9.71 (+26.7 bps) vs anchor
- ATR14: 97.0488 pts (2.661%) · RSI14: 42.9
- EMA: bearish stack (9<20<50)
- MACD: bullish (hist 1.4328)
- VWAP (UTC day): 3645.8813 — price above
- ⚠ spot metals/FX closed — closed Friday 21:00 UTC
- ⚠ FALLBACK: bars are GC=F futures ~156 bps above spot. ATR/RSI/MACD transfer across the basis; bar-derived LEVELS do not — do not read them as spot levels

## NAS100 — RE_ANCHOR
- price: **28003.5117** (STALE) as-of 2026-12-24T18:00:00Z
- session: O 27945.75 H 28118.4492 L 27938.3398 · gap +80.7109
- prior: H 27879.9102 L 27413.8203 C 27865.0391
- ATR14: 644.0589 pts (2.3%) · RSI14: 56.75
- EMA: mixed / no clean stack
- MACD: bullish (hist 245.7023)
- VWAP (session): 28047.5177 — price below
- OR15: 27938.3379–28067.2832
- ⚠ US equities closed — outside 13:30–20:00 UTC (now 23:59)

## BTCUSD — MAP_ONLY
- price: **49856.8** (SINGLE) as-of 2026-12-25T23:59:27Z

## Data gaps

- `XAUUSD` **quote** — mt5:XAUUSDm:tick is 211861 min old — excluded from anchor
- `XAUUSD` **quote[2]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **daily bars[0]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **price_freshness** — spot metals/FX closed — closed Friday 21:00 UTC
- `XAUUSD` **proxy check** — https://api.binance.com/api/v3/ticker/price?symbol=XAUTUSDT -> HTTP 451
- `XAUUSD` **opening_range_15m** — no session open to anchor to (utc_day)
- `NAS100` **quote** — mt5:USTECm:tick is 211864 min old — excluded from anchor
- `NAS100` **quote** — cnbc:NDX:quote is 1679 min old — excluded from anchor
- `NAS100` **price_freshness** — US equities closed — outside 13:30–20:00 UTC (now 23:59)
- `BTCUSD` **quote[0]** — https://api.binance.com/api/v3/ticker/price?symbol=BTCUSDT -> HTTP 451
- `BTCUSD` **quote** — mt5:BTCUSDm:tick is 209753 min old — excluded from anchor
- `BTCUSD` **daily bars[0]** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=1d&limit=200 -> HTTP 451
- `BTCUSD` **intraday bars** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=5m&limit=288 -> HTTP 451
- `BTCUSD` **session** — no daily bars — levels and indicators unavailable
- `BTCUSD` **vwap** — no intraday source — VWAP and OR unavailable

## Warnings

- XAUUSD: primary bar source failed, using fallback yahoo:GC=F:1d
