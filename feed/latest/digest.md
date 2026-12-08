# Feed digest — 2026-12-08T03:12:49Z

**Desk grade: RE_ANCHOR** (schema v1, run `20261208T031249Z`)

> Feed is corroboration. The live broker print remains primary truth (playbook §2b).

## XAUUSD — MAP_ONLY
- price: **3779.9099** (SINGLE) as-of 2026-12-08T03:12:24Z
- session: O 3805.2 H 3820.8999 L 3786.6001 · gap +20.3999
- prior: H 3847.8 L 3771.6001 C 3784.8
- basis: bars (`yahoo:GC=F:1d`) run +29.1902 (+77.2 bps) vs anchor
- ATR14: 109.1678 pts (2.866%) · RSI14: 49.52
- EMA: bearish stack (9<20<50)
- MACD: bullish (hist 30.9071)
- VWAP (UTC day): 3804.0537 — price above
- ⚠ FALLBACK: bars are GC=F futures ~156 bps above spot. ATR/RSI/MACD transfer across the basis; bar-derived LEVELS do not — do not read them as spot levels

## NAS100 — RE_ANCHOR
- price: **26454.1836** (STALE) as-of 2026-12-07T21:00:00Z
- session: O 26565.418 H 26635.7305 L 26342.6465 · gap -329.9727
- prior: H 27274.0898 L 26791.5391 C 26895.3906
- ATR14: 745.8125 pts (2.819%) · RSI14: 42.36
- EMA: bearish stack (9<20<50)
- MACD: bullish (hist 113.7018)
- VWAP (session): 26466.0669 — price below
- OR15: 26379.0234–26552.8027
- ⚠ US equities closed — outside 13:30–20:00 UTC (now 03:12)

## BTCUSD — MAP_ONLY
- price: **46650.93** (SINGLE) as-of 2026-12-08T03:12:50Z

## Data gaps

- `XAUUSD` **quote** — mt5:XAUUSDm:tick is 186135 min old — excluded from anchor
- `XAUUSD` **quote[2]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **daily bars[0]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **proxy check** — https://api.binance.com/api/v3/ticker/price?symbol=XAUTUSDT -> HTTP 451
- `XAUUSD` **opening_range_15m** — no session open to anchor to (utc_day)
- `NAS100` **quote** — mt5:USTECm:tick is 186138 min old — excluded from anchor
- `NAS100` **quote** — cnbc:NDX:quote is 297 min old — excluded from anchor
- `NAS100` **price_freshness** — US equities closed — outside 13:30–20:00 UTC (now 03:12)
- `BTCUSD` **quote[0]** — https://api.binance.com/api/v3/ticker/price?symbol=BTCUSDT -> HTTP 451
- `BTCUSD` **quote** — mt5:BTCUSDm:tick is 184027 min old — excluded from anchor
- `BTCUSD` **daily bars[0]** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=1d&limit=200 -> HTTP 451
- `BTCUSD` **intraday bars** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=5m&limit=288 -> HTTP 451
- `BTCUSD` **session** — no daily bars — levels and indicators unavailable
- `BTCUSD` **vwap** — no intraday source — VWAP and OR unavailable

## Warnings

- XAUUSD: primary bar source failed, using fallback yahoo:GC=F:1d
