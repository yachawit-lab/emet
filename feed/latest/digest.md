# Feed digest — 2026-12-15T00:20:39Z

**Desk grade: RE_ANCHOR** (schema v1, run `20261215T002039Z`)

> Feed is corroboration. The live broker print remains primary truth (playbook §2b).

## XAUUSD — MAP_ONLY
- price: **3675.6201** (SINGLE) as-of 2026-12-15T00:20:32Z
- session: O 3686.1001 H 3687.8999 L 3673.3 · gap -57.5999
- prior: H 3763.1001 L 3662.3 C 3743.7
- basis: bars (`yahoo:GC=F:1d`) run +12.0799 (+32.9 bps) vs anchor
- ATR14: 111.6621 pts (3.028%) · RSI14: 41.15
- EMA: bearish stack (9<20<50)
- MACD: bullish (hist 20.3639)
- VWAP (UTC day): 3682.5578 — price above
- ⚠ FALLBACK: bars are GC=F futures ~156 bps above spot. ATR/RSI/MACD transfer across the basis; bar-derived LEVELS do not — do not read them as spot levels

## NAS100 — RE_ANCHOR
- price: **25951.6309** (STALE) as-of 2026-12-14T21:00:00Z
- session: O 26348.9883 H 26700.7246 L 25947.6094 · gap +36.1387
- prior: H 26496.6094 L 25946.8301 C 26312.8496
- ATR14: 719.4358 pts (2.772%) · RSI14: 40.57
- EMA: bearish stack (9<20<50)
- MACD: bullish (hist 3.1841)
- VWAP (session): 26400.013 — price below
- OR15: 26346.3965–26667.0312
- ⚠ US equities closed — outside 13:30–20:00 UTC (now 00:20)

## BTCUSD — MAP_ONLY
- price: **45591.41** (SINGLE) as-of 2026-12-15T00:20:41Z

## Data gaps

- `XAUUSD` **quote** — mt5:XAUUSDm:tick is 196043 min old — excluded from anchor
- `XAUUSD` **quote[2]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **daily bars[0]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **proxy check** — https://api.binance.com/api/v3/ticker/price?symbol=XAUTUSDT -> HTTP 451
- `XAUUSD` **opening_range_15m** — no session open to anchor to (utc_day)
- `NAS100` **quote** — mt5:USTECm:tick is 196046 min old — excluded from anchor
- `NAS100` **quote** — cnbc:NDX:quote is 125 min old — excluded from anchor
- `NAS100` **price_freshness** — US equities closed — outside 13:30–20:00 UTC (now 00:20)
- `BTCUSD` **quote[0]** — https://api.binance.com/api/v3/ticker/price?symbol=BTCUSDT -> HTTP 451
- `BTCUSD` **quote** — mt5:BTCUSDm:tick is 193935 min old — excluded from anchor
- `BTCUSD` **daily bars[0]** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=1d&limit=200 -> HTTP 451
- `BTCUSD` **intraday bars** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=5m&limit=288 -> HTTP 451
- `BTCUSD` **session** — no daily bars — levels and indicators unavailable
- `BTCUSD` **vwap** — no intraday source — VWAP and OR unavailable

## Warnings

- XAUUSD: primary bar source failed, using fallback yahoo:GC=F:1d
