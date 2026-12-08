# Feed digest — 2026-12-08T22:34:46Z

**Desk grade: RE_ANCHOR** (schema v1, run `20261208T223446Z`)

> Feed is corroboration. The live broker print remains primary truth (playbook §2b).

## XAUUSD — MAP_ONLY
- price: **3759.04** (SINGLE) as-of 2026-12-08T22:34:26Z
- session: O 3825.6001 H 3826.3 L 3778.8999 · gap +40.8
- prior: H 3847.8 L 3771.6001 C 3784.8
- basis: bars (`yahoo:GC=F:1d`) run +24.5601 (+65.3 bps) vs anchor
- ATR14: 109.9749 pts (2.907%) · RSI14: 47.75
- EMA: bearish stack (9<20<50)
- MACD: bullish (hist 29.2797)
- VWAP (UTC day): 3801.6725 — price below
- ⚠ FALLBACK: bars are GC=F futures ~156 bps above spot. ATR/RSI/MACD transfer across the basis; bar-derived LEVELS do not — do not read them as spot levels

## NAS100 — RE_ANCHOR
- price: **26691.377** (STALE) as-of 2026-12-08T22:15:59Z
- session: O 26560.375 H 26785.7168 L 26456.166 · gap +106.1953
- prior: H 26635.7305 L 26342.6504 C 26454.1797
- basis: bars (`yahoo:^NDX:1d`) run -0.0 (-0.0 bps) vs anchor
- ATR14: 716.2067 pts (2.683%) · RSI14: 44.38
- EMA: bearish stack (9<20<50)
- MACD: bullish (hist 98.2864)
- VWAP (session): 26606.2176 — price above
- OR15: 26523.9902–26696.8203
- ⚠ US equities closed — outside 13:30–20:00 UTC (now 22:34)

## BTCUSD — MAP_ONLY
- price: **47569.63** (SINGLE) as-of 2026-12-08T22:34:48Z

## Data gaps

- `XAUUSD` **quote** — mt5:XAUUSDm:tick is 187297 min old — excluded from anchor
- `XAUUSD` **quote[2]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **daily bars[0]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **proxy check** — https://api.binance.com/api/v3/ticker/price?symbol=XAUTUSDT -> HTTP 451
- `XAUUSD` **opening_range_15m** — no session open to anchor to (utc_day)
- `NAS100` **quote** — mt5:USTECm:tick is 187300 min old — excluded from anchor
- `NAS100` **price_freshness** — US equities closed — outside 13:30–20:00 UTC (now 22:34)
- `BTCUSD` **quote[0]** — https://api.binance.com/api/v3/ticker/price?symbol=BTCUSDT -> HTTP 451
- `BTCUSD` **quote** — mt5:BTCUSDm:tick is 185189 min old — excluded from anchor
- `BTCUSD` **daily bars[0]** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=1d&limit=200 -> HTTP 451
- `BTCUSD` **intraday bars** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=5m&limit=288 -> HTTP 451
- `BTCUSD` **session** — no daily bars — levels and indicators unavailable
- `BTCUSD` **vwap** — no intraday source — VWAP and OR unavailable

## Warnings

- XAUUSD: primary bar source failed, using fallback yahoo:GC=F:1d
