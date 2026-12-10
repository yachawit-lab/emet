# Feed digest — 2026-12-10T03:59:02Z

**Desk grade: RE_ANCHOR** (schema v1, run `20261210T035902Z`)

> Feed is corroboration. The live broker print remains primary truth (playbook §2b).

## XAUUSD — MAP_ONLY
- price: **3778.6599** (SINGLE) as-of 2026-12-10T03:58:37Z
- session: O 3857.7 H 3867.1001 L 3777.1001 · gap +55.8999
- prior: H 3881.2 L 3740.0 C 3801.8
- basis: bars (`yahoo:GC=F:1d`) run +27.9402 (+73.9 bps) vs anchor
- ATR14: 110.6193 pts (2.906%) · RSI14: 49.43
- EMA: bearish stack (9<20<50)
- MACD: bullish (hist 33.0796)
- VWAP (UTC day): 3806.9314 — price below
- ⚠ FALLBACK: bars are GC=F futures ~156 bps above spot. ATR/RSI/MACD transfer across the basis; bar-derived LEVELS do not — do not read them as spot levels

## NAS100 — RE_ANCHOR
- price: **26852.4395** (STALE) as-of 2026-12-09T21:00:00Z
- session: O 26573.7129 H 26914.2637 L 26352.2656 · gap -117.668
- prior: H 26785.7207 L 26456.1699 C 26691.3809
- ATR14: 705.1916 pts (2.626%) · RSI14: 45.77
- EMA: bearish stack (9<20<50)
- MACD: bullish (hist 98.5504)
- VWAP (session): 26757.7216 — price below
- OR15: 26573.9961–26818.0547
- ⚠ US equities closed — outside 13:30–20:00 UTC (now 03:59)

## BTCUSD — MAP_ONLY
- price: **48860.12** (SINGLE) as-of 2026-12-10T03:59:04Z

## Data gaps

- `XAUUSD` **quote** — mt5:XAUUSDm:tick is 189061 min old — excluded from anchor
- `XAUUSD` **quote[2]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **daily bars[0]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **proxy check** — https://api.binance.com/api/v3/ticker/price?symbol=XAUTUSDT -> HTTP 451
- `XAUUSD` **opening_range_15m** — no session open to anchor to (utc_day)
- `NAS100` **quote** — mt5:USTECm:tick is 189064 min old — excluded from anchor
- `NAS100` **quote** — cnbc:NDX:quote is 343 min old — excluded from anchor
- `NAS100` **price_freshness** — US equities closed — outside 13:30–20:00 UTC (now 03:59)
- `BTCUSD` **quote[0]** — https://api.binance.com/api/v3/ticker/price?symbol=BTCUSDT -> HTTP 451
- `BTCUSD` **quote** — mt5:BTCUSDm:tick is 186953 min old — excluded from anchor
- `BTCUSD` **daily bars[0]** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=1d&limit=200 -> HTTP 451
- `BTCUSD` **intraday bars** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=5m&limit=288 -> HTTP 451
- `BTCUSD` **session** — no daily bars — levels and indicators unavailable
- `BTCUSD` **vwap** — no intraday source — VWAP and OR unavailable

## Warnings

- XAUUSD: primary bar source failed, using fallback yahoo:GC=F:1d
