# Feed digest — 2027-01-01T21:02:03Z

**Desk grade: RE_ANCHOR** (schema v1, run `20270101T210203Z`)

> Feed is corroboration. The live broker print remains primary truth (playbook §2b).

## XAUUSD — RE_ANCHOR
- price: **3577.6299** (STALE) as-of 2027-01-01T21:02:00Z
- session: O 3537.3999 H 3606.0 L 3519.3999 · gap +3.7998
- prior: H 3583.0 L 3524.7 C 3533.6001
- basis: bars (`yahoo:GC=F:1d`) run +19.0701 (+53.3 bps) vs anchor
- ATR14: 91.3558 pts (2.54%) · RSI14: 42.05
- EMA: bearish stack (9<20<50)
- MACD: bearish (hist -3.1858)
- ⚠ spot metals/FX closed — closed Friday 21:00 UTC
- ⚠ FALLBACK: bars are GC=F futures ~156 bps above spot. ATR/RSI/MACD transfer across the basis; bar-derived LEVELS do not — do not read them as spot levels

## NAS100 — RE_ANCHOR
- price: **27264.3613** (STALE) as-of 2026-12-31T21:00:00Z
- session: O 27521.2891 H 27536.7207 L 27027.9395 · gap -33.8906
- prior: H 27887.6406 L 27374.3496 C 27555.1797
- ATR14: 585.7945 pts (2.149%) · RSI14: 49.23
- EMA: mixed / no clean stack
- MACD: bullish (hist 110.3673)
- VWAP (session): 27204.4277 — price below
- OR15: 27342.7754–27533.1445
- ⚠ US equities closed — outside 13:30–20:00 UTC (now 21:02)

## BTCUSD — MAP_ONLY
- price: **48721.84** (SINGLE) as-of 2027-01-01T21:02:04Z

## Data gaps

- `XAUUSD` **quote** — mt5:XAUUSDm:tick is 221764 min old — excluded from anchor
- `XAUUSD` **quote[2]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **daily bars[0]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **intraday bars** — yahoo: unexpected payload for GC=F: 'timestamp'
- `XAUUSD` **price_freshness** — spot metals/FX closed — closed Friday 21:00 UTC
- `XAUUSD` **proxy check** — https://api.binance.com/api/v3/ticker/price?symbol=XAUTUSDT -> HTTP 451
- `XAUUSD` **vwap** — no intraday source — VWAP and OR unavailable
- `NAS100` **quote** — mt5:USTECm:tick is 221767 min old — excluded from anchor
- `NAS100` **quote** — cnbc:NDX:quote is 1502 min old — excluded from anchor
- `NAS100` **price_freshness** — US equities closed — outside 13:30–20:00 UTC (now 21:02)
- `BTCUSD` **quote[0]** — https://api.binance.com/api/v3/ticker/price?symbol=BTCUSDT -> HTTP 451
- `BTCUSD` **quote** — mt5:BTCUSDm:tick is 219656 min old — excluded from anchor
- `BTCUSD` **daily bars[0]** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=1d&limit=200 -> HTTP 451
- `BTCUSD` **intraday bars** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=5m&limit=288 -> HTTP 451
- `BTCUSD` **session** — no daily bars — levels and indicators unavailable
- `BTCUSD` **vwap** — no intraday source — VWAP and OR unavailable

## Warnings

- XAUUSD: primary bar source failed, using fallback yahoo:GC=F:1d
