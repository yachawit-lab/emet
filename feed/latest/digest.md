# Feed digest — 2026-12-10T01:40:28Z

**Desk grade: RE_ANCHOR** (schema v1, run `20261210T014028Z`)

> Feed is corroboration. The live broker print remains primary truth (playbook §2b).

## XAUUSD — MAP_ONLY
- price: **3782.3201** (SINGLE) as-of 2026-12-10T01:40:07Z
- session: O 3857.7 H 3867.1001 L 3801.3 · gap +60.5999
- prior: H 3826.3 L 3778.8999 C 3797.1001
- basis: bars (`yahoo:GC=F:1d`) run +31.9799 (+84.6 bps) vs anchor
- ATR14: 107.1197 pts (2.808%) · RSI14: 49.96
- EMA: bearish stack (9<20<50)
- MACD: bullish (hist 33.0804)
- VWAP (UTC day): 3828.6054 — price below
- ⚠ FALLBACK: bars are GC=F futures ~156 bps above spot. ATR/RSI/MACD transfer across the basis; bar-derived LEVELS do not — do not read them as spot levels

## NAS100 — RE_ANCHOR
- price: **26852.4395** (STALE) as-of 2026-12-09T21:00:00Z
- session: O 26573.7129 H 26914.2637 L 26352.2656 · gap -117.668
- prior: H 26785.7207 L 26456.1699 C 26691.3809
- ATR14: 705.1916 pts (2.626%) · RSI14: 45.77
- EMA: bearish stack (9<20<50)
- MACD: bullish (hist 98.5504)
- VWAP (session): 26754.5893 — price below
- OR15: 26573.9961–26818.0547
- ⚠ US equities closed — outside 13:30–20:00 UTC (now 01:40)

## BTCUSD — MAP_ONLY
- price: **49267.55** (SINGLE) as-of 2026-12-10T01:40:30Z

## Data gaps

- `XAUUSD` **quote** — mt5:XAUUSDm:tick is 188922 min old — excluded from anchor
- `XAUUSD` **quote[2]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **daily bars[0]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **proxy check** — https://api.binance.com/api/v3/ticker/price?symbol=XAUTUSDT -> HTTP 451
- `XAUUSD` **opening_range_15m** — no session open to anchor to (utc_day)
- `NAS100` **quote** — mt5:USTECm:tick is 188925 min old — excluded from anchor
- `NAS100` **quote** — cnbc:NDX:quote is 204 min old — excluded from anchor
- `NAS100` **price_freshness** — US equities closed — outside 13:30–20:00 UTC (now 01:40)
- `BTCUSD` **quote[0]** — https://api.binance.com/api/v3/ticker/price?symbol=BTCUSDT -> HTTP 451
- `BTCUSD` **quote** — mt5:BTCUSDm:tick is 186814 min old — excluded from anchor
- `BTCUSD` **daily bars[0]** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=1d&limit=200 -> HTTP 451
- `BTCUSD` **intraday bars** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=5m&limit=288 -> HTTP 451
- `BTCUSD` **session** — no daily bars — levels and indicators unavailable
- `BTCUSD` **vwap** — no intraday source — VWAP and OR unavailable

## Warnings

- XAUUSD: primary bar source failed, using fallback yahoo:GC=F:1d
