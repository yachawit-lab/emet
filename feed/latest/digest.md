# Feed digest — 2026-12-02T01:03:20Z

**Desk grade: RE_ANCHOR** (schema v1, run `20261202T010320Z`)

> Feed is corroboration. The live broker print remains primary truth (playbook §2b).

## XAUUSD — MAP_ONLY
- price: **3585.47** (SINGLE) as-of 2026-12-02T01:03:14Z
- session: O 3633.0 H 3635.0 L 3607.1001 · gap -32.8
- prior: H 3731.3 L 3634.6001 C 3665.8
- basis: bars (`yahoo:GC=F:1d`) run +24.6301 (+68.7 bps) vs anchor
- ATR14: 109.5427 pts (3.034%) · RSI14: 36.39
- EMA: bearish stack (9<20<50)
- MACD: bearish (hist -10.8146)
- VWAP (UTC day): 3616.6313 — price below
- ⚠ FALLBACK: bars are GC=F futures ~156 bps above spot. ATR/RSI/MACD transfer across the basis; bar-derived LEVELS do not — do not read them as spot levels

## NAS100 — RE_ANCHOR
- price: **27523.7676** (STALE) as-of 2026-12-01T21:00:00Z
- session: O 27203.9434 H 27570.9336 L 27103.3848 · gap +138.5137
- prior: H 27191.7402 L 26853.8594 C 27065.4297
- ATR14: 811.8776 pts (2.95%) · RSI14: 49.51
- EMA: bearish stack (9<20<50)
- MACD: bullish (hist 107.5443)
- VWAP (session): 27359.0801 — price above
- OR15: 27106.4512–27216.6602
- ⚠ US equities closed — outside 13:30–20:00 UTC (now 01:03)

## BTCUSD — MAP_ONLY
- price: **59732.43** (SINGLE) as-of 2026-12-02T01:03:22Z

## Data gaps

- `XAUUSD` **quote** — mt5:XAUUSDm:tick is 177365 min old — excluded from anchor
- `XAUUSD` **quote[2]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **daily bars[0]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **proxy check** — https://api.binance.com/api/v3/ticker/price?symbol=XAUTUSDT -> HTTP 451
- `XAUUSD` **opening_range_15m** — no session open to anchor to (utc_day)
- `NAS100` **quote** — mt5:USTECm:tick is 177368 min old — excluded from anchor
- `NAS100` **quote** — cnbc:NDX:quote is 167 min old — excluded from anchor
- `NAS100` **price_freshness** — US equities closed — outside 13:30–20:00 UTC (now 01:03)
- `BTCUSD` **quote[0]** — https://api.binance.com/api/v3/ticker/price?symbol=BTCUSDT -> HTTP 451
- `BTCUSD` **quote** — mt5:BTCUSDm:tick is 175257 min old — excluded from anchor
- `BTCUSD` **daily bars[0]** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=1d&limit=200 -> HTTP 451
- `BTCUSD` **intraday bars** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=5m&limit=288 -> HTTP 451
- `BTCUSD` **session** — no daily bars — levels and indicators unavailable
- `BTCUSD` **vwap** — no intraday source — VWAP and OR unavailable

## Warnings

- XAUUSD: primary bar source failed, using fallback yahoo:GC=F:1d
