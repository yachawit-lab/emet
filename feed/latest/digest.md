# Feed digest — 2026-12-11T10:15:09Z

**Desk grade: RE_ANCHOR** (schema v1, run `20261211T101509Z`)

> Feed is corroboration. The live broker print remains primary truth (playbook §2b).

## XAUUSD — MAP_ONLY
- price: **3729.3799** (SINGLE) as-of 2026-12-11T10:14:54Z
- session: O 3704.8999 H 3756.1001 L 3662.3 · gap -40.9001
- prior: H 3867.1001 L 3702.8999 C 3745.8
- basis: bars (`yahoo:GC=F:1d`) run +25.8201 (+69.2 bps) vs anchor
- ATR14: 114.3373 pts (3.045%) · RSI14: 45.9
- EMA: bearish stack (9<20<50)
- MACD: bullish (hist 27.1107)
- VWAP (UTC day): 3701.8051 — price above
- ⚠ FALLBACK: bars are GC=F futures ~156 bps above spot. ATR/RSI/MACD transfer across the basis; bar-derived LEVELS do not — do not read them as spot levels

## NAS100 — RE_ANCHOR
- price: **25980.1172** (STALE) as-of 2026-12-10T21:00:00Z
- session: O 26588.4609 H 26995.0 L 25946.6406 · gap -263.9785
- prior: H 26914.2598 L 26352.2695 C 26852.4395
- ATR14: 729.6978 pts (2.809%) · RSI14: 39.95
- EMA: bearish stack (9<20<50)
- MACD: bullish (hist 42.4557)
- VWAP (session): 26405.6304 — price below
- OR15: 26619.6562–26991.2852
- ⚠ US equities closed — outside 13:30–20:00 UTC (now 10:15)

## BTCUSD — MAP_ONLY
- price: **46905.62** (SINGLE) as-of 2026-12-11T10:15:10Z

## Data gaps

- `XAUUSD` **quote** — mt5:XAUUSDm:tick is 190877 min old — excluded from anchor
- `XAUUSD` **quote[2]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **daily bars[0]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **proxy check** — https://api.binance.com/api/v3/ticker/price?symbol=XAUTUSDT -> HTTP 451
- `XAUUSD` **opening_range_15m** — no session open to anchor to (utc_day)
- `NAS100` **quote** — mt5:USTECm:tick is 190880 min old — excluded from anchor
- `NAS100` **quote** — cnbc:NDX:quote is 855 min old — excluded from anchor
- `NAS100` **price_freshness** — US equities closed — outside 13:30–20:00 UTC (now 10:15)
- `BTCUSD` **quote[0]** — https://api.binance.com/api/v3/ticker/price?symbol=BTCUSDT -> HTTP 451
- `BTCUSD` **quote** — mt5:BTCUSDm:tick is 188769 min old — excluded from anchor
- `BTCUSD` **daily bars[0]** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=1d&limit=200 -> HTTP 451
- `BTCUSD` **intraday bars** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=5m&limit=288 -> HTTP 451
- `BTCUSD` **session** — no daily bars — levels and indicators unavailable
- `BTCUSD` **vwap** — no intraday source — VWAP and OR unavailable

## Warnings

- XAUUSD: primary bar source failed, using fallback yahoo:GC=F:1d
