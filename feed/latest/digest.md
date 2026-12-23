# Feed digest — 2026-12-23T00:29:02Z

**Desk grade: RE_ANCHOR** (schema v1, run `20261223T002902Z`)

> Feed is corroboration. The live broker print remains primary truth (playbook §2b).

## XAUUSD — MAP_ONLY
- price: **3604.3101** (SINGLE) as-of 2026-12-23T00:28:37Z
- session: O 3616.1001 H 3622.6001 L 3615.5 · gap -19.7998
- prior: H 3708.0 L 3628.8 C 3635.8999
- basis: bars (`yahoo:GC=F:1d`) run +13.1899 (+36.6 bps) vs anchor
- ATR14: 99.9981 pts (2.764%) · RSI14: 39.92
- EMA: bearish stack (9<20<50)
- MACD: bullish (hist 2.4371)
- VWAP (UTC day): 3618.9053 — price below
- ⚠ FALLBACK: bars are GC=F futures ~156 bps above spot. ATR/RSI/MACD transfer across the basis; bar-derived LEVELS do not — do not read them as spot levels

## NAS100 — RE_ANCHOR
- price: **27528.2559** (STALE) as-of 2026-12-22T21:00:00Z
- session: O 27504.8418 H 27551.2227 L 27290.3809 · gap -393.0781
- prior: H 28038.5996 L 27682.3105 C 27897.9199
- ATR14: 690.1152 pts (2.507%) · RSI14: 53.26
- EMA: mixed / no clean stack
- MACD: bullish (hist 226.3967)
- VWAP (session): 27430.9736 — price above
- OR15: 27425.002–27545.666
- ⚠ US equities closed — outside 13:30–20:00 UTC (now 00:29)

## BTCUSD — MAP_ONLY
- price: **47582.1** (SINGLE) as-of 2026-12-23T00:29:03Z

## Data gaps

- `XAUUSD` **quote** — mt5:XAUUSDm:tick is 207571 min old — excluded from anchor
- `XAUUSD` **quote[2]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **daily bars[0]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **proxy check** — https://api.binance.com/api/v3/ticker/price?symbol=XAUTUSDT -> HTTP 451
- `XAUUSD` **opening_range_15m** — no session open to anchor to (utc_day)
- `NAS100` **quote** — mt5:USTECm:tick is 207574 min old — excluded from anchor
- `NAS100` **quote** — cnbc:NDX:quote is 133 min old — excluded from anchor
- `NAS100` **price_freshness** — US equities closed — outside 13:30–20:00 UTC (now 00:29)
- `BTCUSD` **quote[0]** — https://api.binance.com/api/v3/ticker/price?symbol=BTCUSDT -> HTTP 451
- `BTCUSD` **quote** — mt5:BTCUSDm:tick is 205463 min old — excluded from anchor
- `BTCUSD` **daily bars[0]** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=1d&limit=200 -> HTTP 451
- `BTCUSD` **intraday bars** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=5m&limit=288 -> HTTP 451
- `BTCUSD` **session** — no daily bars — levels and indicators unavailable
- `BTCUSD` **vwap** — no intraday source — VWAP and OR unavailable

## Warnings

- XAUUSD: primary bar source failed, using fallback yahoo:GC=F:1d
