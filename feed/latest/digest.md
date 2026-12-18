# Feed digest — 2026-12-18T23:42:52Z

**Desk grade: RE_ANCHOR** (schema v1, run `20261218T234252Z`)

> Feed is corroboration. The live broker print remains primary truth (playbook §2b).

## XAUUSD — RE_ANCHOR
- price: **3657.75** (STALE) as-of 2026-12-18T23:42:40Z
- session: O 3717.5 H 3731.8 L 3644.2 · gap -17.1001
- prior: H 3739.1001 L 3671.0 C 3734.6001
- basis: bars (`yahoo:GC=F:1d`) run +17.3501 (+47.4 bps) vs anchor
- ATR14: 108.1917 pts (2.944%) · RSI14: 43.26
- EMA: bearish stack (9<20<50)
- MACD: bullish (hist 10.5389)
- VWAP (UTC day): 3673.3906 — price above
- ⚠ spot metals/FX closed — closed Friday 21:00 UTC
- ⚠ FALLBACK: bars are GC=F futures ~156 bps above spot. ATR/RSI/MACD transfer across the basis; bar-derived LEVELS do not — do not read them as spot levels

## NAS100 — RE_ANCHOR
- price: **27826.7617** (STALE) as-of 2026-12-18T21:00:00Z
- session: O 27336.3691 H 27838.7852 L 27245.5273 · gap -69.9199
- prior: H 27411.2793 L 26715.6602 C 27406.2891
- ATR14: 722.6426 pts (2.597%) · RSI14: 56.0
- EMA: bearish stack (9<20<50)
- MACD: bullish (hist 173.9849)
- VWAP (session): 27590.37 — price above
- OR15: 27247.0137–27421.0352
- ⚠ US equities closed — outside 13:30–20:00 UTC (now 23:42)

## BTCUSD — MAP_ONLY
- price: **45804.12** (SINGLE) as-of 2026-12-18T23:42:53Z

## Data gaps

- `XAUUSD` **quote** — mt5:XAUUSDm:tick is 201765 min old — excluded from anchor
- `XAUUSD` **quote[2]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **daily bars[0]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **price_freshness** — spot metals/FX closed — closed Friday 21:00 UTC
- `XAUUSD` **proxy check** — https://api.binance.com/api/v3/ticker/price?symbol=XAUTUSDT -> HTTP 451
- `XAUUSD` **opening_range_15m** — no session open to anchor to (utc_day)
- `NAS100` **quote** — mt5:USTECm:tick is 201768 min old — excluded from anchor
- `NAS100` **quote** — cnbc:NDX:quote is 87 min old — excluded from anchor
- `NAS100` **price_freshness** — US equities closed — outside 13:30–20:00 UTC (now 23:42)
- `BTCUSD` **quote[0]** — https://api.binance.com/api/v3/ticker/price?symbol=BTCUSDT -> HTTP 451
- `BTCUSD` **quote** — mt5:BTCUSDm:tick is 199657 min old — excluded from anchor
- `BTCUSD` **daily bars[0]** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=1d&limit=200 -> HTTP 451
- `BTCUSD` **intraday bars** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=5m&limit=288 -> HTTP 451
- `BTCUSD` **session** — no daily bars — levels and indicators unavailable
- `BTCUSD` **vwap** — no intraday source — VWAP and OR unavailable

## Warnings

- XAUUSD: primary bar source failed, using fallback yahoo:GC=F:1d
