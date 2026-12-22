# Feed digest — 2026-12-22T20:02:56Z

**Desk grade: RE_ANCHOR** (schema v1, run `20261222T200256Z`)

> Feed is corroboration. The live broker print remains primary truth (playbook §2b).

## XAUUSD — MAP_ONLY
- price: **3595.26** (SINGLE) as-of 2026-12-22T20:02:37Z
- session: O 3635.6001 H 3646.3999 L 3583.8999 · gap -0.2998
- prior: H 3708.0 L 3628.8 C 3635.8999
- basis: bars (`yahoo:GC=F:1d`) run +16.1399 (+44.9 bps) vs anchor
- ATR14: 103.0053 pts (2.852%) · RSI14: 39.58
- EMA: bearish stack (9<20<50)
- MACD: bullish (hist 2.0478)
- VWAP (UTC day): 3614.0863 — price below
- ⚠ FALLBACK: bars are GC=F futures ~156 bps above spot. ATR/RSI/MACD transfer across the basis; bar-derived LEVELS do not — do not read them as spot levels

## NAS100 — RE_ANCHOR
- price: **27458.245** (STALE) as-of 2026-12-22T20:02:57Z
- session: O 27504.8418 H 27551.2227 L 27290.3809 · gap -393.0781
- prior: H 28038.5996 L 27682.3105 C 27897.9199
- basis: bars (`yahoo:^NDX:1d`) run -0.0536 (-0.0 bps) vs anchor
- ATR14: 690.1221 pts (2.513%) · RSI14: 52.69
- EMA: mixed / no clean stack
- MACD: bullish (hist 221.9202)
- VWAP (session): 27430.9736 — price above
- OR15: 27425.002–27545.666
- ⚠ US equities closed — outside 13:30–20:00 UTC (now 20:02)

## BTCUSD — MAP_ONLY
- price: **45442.24** (SINGLE) as-of 2026-12-22T20:02:57Z

## Data gaps

- `XAUUSD` **quote** — mt5:XAUUSDm:tick is 207305 min old — excluded from anchor
- `XAUUSD` **quote[2]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **daily bars[0]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **proxy check** — https://api.binance.com/api/v3/ticker/price?symbol=XAUTUSDT -> HTTP 451
- `XAUUSD` **opening_range_15m** — no session open to anchor to (utc_day)
- `NAS100` **quote** — mt5:USTECm:tick is 207308 min old — excluded from anchor
- `NAS100` **price_freshness** — US equities closed — outside 13:30–20:00 UTC (now 20:02)
- `BTCUSD` **quote[0]** — https://api.binance.com/api/v3/ticker/price?symbol=BTCUSDT -> HTTP 451
- `BTCUSD` **quote** — mt5:BTCUSDm:tick is 205197 min old — excluded from anchor
- `BTCUSD` **daily bars[0]** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=1d&limit=200 -> HTTP 451
- `BTCUSD` **intraday bars** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=5m&limit=288 -> HTTP 451
- `BTCUSD` **session** — no daily bars — levels and indicators unavailable
- `BTCUSD` **vwap** — no intraday source — VWAP and OR unavailable

## Warnings

- XAUUSD: primary bar source failed, using fallback yahoo:GC=F:1d
