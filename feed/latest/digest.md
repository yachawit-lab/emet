# Feed digest — 2026-12-15T10:39:57Z

**Desk grade: RE_ANCHOR** (schema v1, run `20261215T103957Z`)

> Feed is corroboration. The live broker print remains primary truth (playbook §2b).

## XAUUSD — MAP_ONLY
- price: **3700.1799** (SINGLE) as-of 2026-12-15T10:39:32Z
- session: O 3686.1001 H 3733.3999 L 3673.3 · gap -3.5
- prior: H 3770.5 L 3675.8 C 3689.6001
- basis: bars (`yahoo:GC=F:1d`) run +22.9202 (+61.9 bps) vs anchor
- ATR14: 109.5909 pts (2.944%) · RSI14: 44.32
- EMA: bearish stack (9<20<50)
- MACD: bullish (hist 18.5241)
- VWAP (UTC day): 3714.5267 — price above
- ⚠ FALLBACK: bars are GC=F futures ~156 bps above spot. ATR/RSI/MACD transfer across the basis; bar-derived LEVELS do not — do not read them as spot levels

## NAS100 — RE_ANCHOR
- price: **25951.6309** (STALE) as-of 2026-12-14T21:00:00Z
- session: O 26348.9902 H 26700.7207 L 25947.6094 · gap +36.1406
- prior: H 26496.6094 L 25946.8301 C 26312.8496
- ATR14: 719.4355 pts (2.772%) · RSI14: 40.57
- EMA: bearish stack (9<20<50)
- MACD: bullish (hist 3.1841)
- VWAP (session): 26397.4662 — price below
- OR15: 26346.3965–26667.0312
- ⚠ US equities closed — outside 13:30–20:00 UTC (now 10:39)

## BTCUSD — MAP_ONLY
- price: **45276.64** (SINGLE) as-of 2026-12-15T10:39:58Z

## Data gaps

- `XAUUSD` **quote** — mt5:XAUUSDm:tick is 196662 min old — excluded from anchor
- `XAUUSD` **quote[2]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **daily bars[0]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **proxy check** — https://api.binance.com/api/v3/ticker/price?symbol=XAUTUSDT -> HTTP 451
- `XAUUSD` **opening_range_15m** — no session open to anchor to (utc_day)
- `NAS100` **quote** — mt5:USTECm:tick is 196665 min old — excluded from anchor
- `NAS100` **quote** — cnbc:NDX:quote is 880 min old — excluded from anchor
- `NAS100` **price_freshness** — US equities closed — outside 13:30–20:00 UTC (now 10:39)
- `BTCUSD` **quote[0]** — https://api.binance.com/api/v3/ticker/price?symbol=BTCUSDT -> HTTP 451
- `BTCUSD` **quote** — mt5:BTCUSDm:tick is 194554 min old — excluded from anchor
- `BTCUSD` **daily bars[0]** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=1d&limit=200 -> HTTP 451
- `BTCUSD` **intraday bars** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=5m&limit=288 -> HTTP 451
- `BTCUSD` **session** — no daily bars — levels and indicators unavailable
- `BTCUSD` **vwap** — no intraday source — VWAP and OR unavailable

## Warnings

- XAUUSD: primary bar source failed, using fallback yahoo:GC=F:1d
