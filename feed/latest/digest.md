# Feed digest — 2026-12-22T19:50:42Z

**Desk grade: MAP_ONLY** (schema v1, run `20261222T195042Z`)

> Feed is corroboration. The live broker print remains primary truth (playbook §2b).

## XAUUSD — MAP_ONLY
- price: **3596.8501** (SINGLE) as-of 2026-12-22T19:50:37Z
- session: O 3635.6001 H 3646.3999 L 3583.8999 · gap -0.2998
- prior: H 3708.0 L 3628.8 C 3635.8999
- basis: bars (`yahoo:GC=F:1d`) run +15.5498 (+43.2 bps) vs anchor
- ATR14: 103.0053 pts (2.851%) · RSI14: 39.63
- EMA: bearish stack (9<20<50)
- MACD: bullish (hist 2.1117)
- VWAP (UTC day): 3614.0953 — price below
- ⚠ FALLBACK: bars are GC=F futures ~156 bps above spot. ATR/RSI/MACD transfer across the basis; bar-derived LEVELS do not — do not read them as spot levels

## NAS100 — MAP_ONLY
- price: **27461.759** (SINGLE) as-of 2026-12-22T19:50:42Z
- session: O 27504.8418 H 27551.2227 L 27290.3809 · gap -393.0781
- prior: H 28038.5996 L 27682.3105 C 27897.9199
- basis: bars (`yahoo:^NDX:1d`) run +0.4969 (+0.2 bps) vs anchor
- ATR14: 690.1221 pts (2.513%) · RSI14: 52.72
- EMA: mixed / no clean stack
- MACD: bullish (hist 222.1796)
- VWAP (session): 27430.5116 — price above
- OR15: 27425.002–27545.666

## BTCUSD — MAP_ONLY
- price: **45269.51** (SINGLE) as-of 2026-12-22T19:50:43Z

## Data gaps

- `XAUUSD` **quote** — mt5:XAUUSDm:tick is 207293 min old — excluded from anchor
- `XAUUSD` **quote[2]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **daily bars[0]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **proxy check** — https://api.binance.com/api/v3/ticker/price?symbol=XAUTUSDT -> HTTP 451
- `XAUUSD` **opening_range_15m** — no session open to anchor to (utc_day)
- `NAS100` **quote** — mt5:USTECm:tick is 207296 min old — excluded from anchor
- `BTCUSD` **quote[0]** — https://api.binance.com/api/v3/ticker/price?symbol=BTCUSDT -> HTTP 451
- `BTCUSD` **quote** — mt5:BTCUSDm:tick is 205185 min old — excluded from anchor
- `BTCUSD` **daily bars[0]** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=1d&limit=200 -> HTTP 451
- `BTCUSD` **intraday bars** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=5m&limit=288 -> HTTP 451
- `BTCUSD` **session** — no daily bars — levels and indicators unavailable
- `BTCUSD` **vwap** — no intraday source — VWAP and OR unavailable

## Warnings

- XAUUSD: primary bar source failed, using fallback yahoo:GC=F:1d
