# Feed digest — 2026-12-22T18:09:09Z

**Desk grade: MAP_ONLY** (schema v1, run `20261222T180909Z`)

> Feed is corroboration. The live broker print remains primary truth (playbook §2b).

## XAUUSD — MAP_ONLY
- price: **3586.6599** (SINGLE) as-of 2026-12-22T18:09:06Z
- session: O 3635.6001 H 3646.3999 L 3583.8999 · gap -0.2998
- prior: H 3708.0 L 3628.8 C 3635.8999
- basis: bars (`yahoo:GC=F:1d`) run +17.5401 (+48.9 bps) vs anchor
- ATR14: 103.0053 pts (2.858%) · RSI14: 39.18
- EMA: bearish stack (9<20<50)
- MACD: bullish (hist 1.5884)
- VWAP (UTC day): 3614.4762 — price below
- ⚠ FALLBACK: bars are GC=F futures ~156 bps above spot. ATR/RSI/MACD transfer across the basis; bar-derived LEVELS do not — do not read them as spot levels

## NAS100 — MAP_ONLY
- price: **27370.645** (SINGLE) as-of 2026-12-22T18:09:10Z
- session: O 27504.8418 H 27551.2227 L 27290.3809 · gap -393.0781
- prior: H 28038.5996 L 27682.3105 C 27897.9199
- basis: bars (`yahoo:^NDX:1d`) run -1.1059 (-0.4 bps) vs anchor
- ATR14: 690.1221 pts (2.521%) · RSI14: 51.98
- EMA: mixed / no clean stack
- MACD: bullish (hist 216.2626)
- VWAP (session): 27423.2057 — price below
- OR15: 27425.002–27545.666

## BTCUSD — MAP_ONLY
- price: **44978.31** (SINGLE) as-of 2026-12-22T18:09:10Z

## Data gaps

- `XAUUSD` **quote** — mt5:XAUUSDm:tick is 207191 min old — excluded from anchor
- `XAUUSD` **quote[2]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **daily bars[0]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **proxy check** — https://api.binance.com/api/v3/ticker/price?symbol=XAUTUSDT -> HTTP 451
- `XAUUSD` **opening_range_15m** — no session open to anchor to (utc_day)
- `NAS100` **quote** — mt5:USTECm:tick is 207194 min old — excluded from anchor
- `BTCUSD` **quote[0]** — https://api.binance.com/api/v3/ticker/price?symbol=BTCUSDT -> HTTP 451
- `BTCUSD` **quote** — mt5:BTCUSDm:tick is 205083 min old — excluded from anchor
- `BTCUSD` **daily bars[0]** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=1d&limit=200 -> HTTP 451
- `BTCUSD` **intraday bars** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=5m&limit=288 -> HTTP 451
- `BTCUSD` **session** — no daily bars — levels and indicators unavailable
- `BTCUSD` **vwap** — no intraday source — VWAP and OR unavailable

## Warnings

- XAUUSD: primary bar source failed, using fallback yahoo:GC=F:1d
