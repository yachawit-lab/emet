# Feed digest — 2026-12-01T04:15:32Z

**Desk grade: RE_ANCHOR** (schema v1, run `20261201T041532Z`)

> Feed is corroboration. The live broker print remains primary truth (playbook §2b).

## XAUUSD — MAP_ONLY
- price: **3660.02** (SINGLE) as-of 2026-12-01T04:15:31Z
- session: O 3653.0 H 3669.0 L 3613.1001 · gap -12.8
- prior: H 3731.3 L 3634.6001 C 3665.8
- basis: bars (`yahoo:GC=F:1d`) run +2.5801 (+7.0 bps) vs anchor
- ATR14: 109.3427 pts (2.985%) · RSI14: 38.67
- EMA: bearish stack (9<20<50)
- MACD: bearish (hist -7.4641)
- VWAP (UTC day): 3636.5914 — price above
- ⚠ FALLBACK: bars are GC=F futures ~156 bps above spot. ATR/RSI/MACD transfer across the basis; bar-derived LEVELS do not — do not read them as spot levels

## NAS100 — RE_ANCHOR
- price: **27065.4316** (STALE) as-of 2026-11-30T21:00:00Z
- session: O 26890.6914 H 27191.7402 L 26853.8574 · gap +164.3008
- prior: H 26757.1992 L 26166.8691 C 26726.3906
- ATR14: 835.436 pts (3.087%) · RSI14: 46.24
- EMA: bearish stack (9<20<50)
- MACD: bullish (hist 29.1607)
- VWAP (session): 27017.7443 — price above
- OR15: 26916.8086–27044.9375
- ⚠ US equities closed — outside 13:30–20:00 UTC (now 04:15)

## BTCUSD — MAP_ONLY
- price: **60434.45** (SINGLE) as-of 2026-12-01T04:15:34Z

## Data gaps

- `XAUUSD` **quote** — mt5:XAUUSDm:tick is 176118 min old — excluded from anchor
- `XAUUSD` **quote[2]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **daily bars[0]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **proxy check** — https://api.binance.com/api/v3/ticker/price?symbol=XAUTUSDT -> HTTP 451
- `XAUUSD` **opening_range_15m** — no session open to anchor to (utc_day)
- `NAS100` **quote** — mt5:USTECm:tick is 176121 min old — excluded from anchor
- `NAS100` **quote** — cnbc:NDX:quote is 360 min old — excluded from anchor
- `NAS100` **price_freshness** — US equities closed — outside 13:30–20:00 UTC (now 04:15)
- `BTCUSD` **quote[0]** — https://api.binance.com/api/v3/ticker/price?symbol=BTCUSDT -> HTTP 451
- `BTCUSD` **quote** — mt5:BTCUSDm:tick is 174010 min old — excluded from anchor
- `BTCUSD` **daily bars[0]** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=1d&limit=200 -> HTTP 451
- `BTCUSD` **intraday bars** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=5m&limit=288 -> HTTP 451
- `BTCUSD` **session** — no daily bars — levels and indicators unavailable
- `BTCUSD` **vwap** — no intraday source — VWAP and OR unavailable

## Warnings

- XAUUSD: primary bar source failed, using fallback yahoo:GC=F:1d
