# Feed digest — 2026-12-24T17:53:04Z

**Desk grade: MAP_ONLY** (schema v1, run `20261224T175304Z`)

> Feed is corroboration. The live broker print remains primary truth (playbook §2b).

## XAUUSD — MAP_ONLY
- price: **3629.96** (SINGLE) as-of 2026-12-24T17:52:41Z
- session: O 3641.6001 H 3677.6001 L 3621.3999 · gap +23.0
- prior: H 3642.2 L 3581.6001 C 3618.6001
- basis: bars (`yahoo:GC=F:1d`) run +18.1401 (+50.0 bps) vs anchor
- ATR14: 97.0485 pts (2.66%) · RSI14: 43.02
- EMA: bearish stack (9<20<50)
- MACD: bullish (hist 1.522)
- VWAP (UTC day): 3645.9472 — price above
- ⚠ FALLBACK: bars are GC=F futures ~156 bps above spot. ATR/RSI/MACD transfer across the basis; bar-derived LEVELS do not — do not read them as spot levels

## NAS100 — MAP_ONLY
- price: **28009.568** (SINGLE) as-of 2026-12-24T17:53:05Z
- session: O 27945.748 H 28118.4531 L 27938.3379 · gap +80.709
- prior: H 27879.9102 L 27413.8203 C 27865.0391
- basis: bars (`yahoo:^NDX:1d`) run +0.0004 (+0.0 bps) vs anchor
- ATR14: 644.0631 pts (2.299%) · RSI14: 56.79
- EMA: mixed / no clean stack
- MACD: bullish (hist 246.0852)
- VWAP (session): 28058.3629 — price below
- OR15: 27938.3379–28067.2832

## BTCUSD — MAP_ONLY
- price: **49668.35** (SINGLE) as-of 2026-12-24T17:53:06Z

## Data gaps

- `XAUUSD` **quote** — mt5:XAUUSDm:tick is 210055 min old — excluded from anchor
- `XAUUSD` **quote[2]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **daily bars[0]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **proxy check** — https://api.binance.com/api/v3/ticker/price?symbol=XAUTUSDT -> HTTP 451
- `XAUUSD` **opening_range_15m** — no session open to anchor to (utc_day)
- `NAS100` **quote** — mt5:USTECm:tick is 210058 min old — excluded from anchor
- `BTCUSD` **quote[0]** — https://api.binance.com/api/v3/ticker/price?symbol=BTCUSDT -> HTTP 451
- `BTCUSD` **quote** — mt5:BTCUSDm:tick is 207947 min old — excluded from anchor
- `BTCUSD` **daily bars[0]** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=1d&limit=200 -> HTTP 451
- `BTCUSD` **intraday bars** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=5m&limit=288 -> HTTP 451
- `BTCUSD` **session** — no daily bars — levels and indicators unavailable
- `BTCUSD` **vwap** — no intraday source — VWAP and OR unavailable

## Warnings

- XAUUSD: primary bar source failed, using fallback yahoo:GC=F:1d
