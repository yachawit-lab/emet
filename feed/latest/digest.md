# Feed digest — 2026-12-23T13:01:02Z

**Desk grade: RE_ANCHOR** (schema v1, run `20261223T130102Z`)

> Feed is corroboration. The live broker print remains primary truth (playbook §2b).

## XAUUSD — MAP_ONLY
- price: **3601.78** (SINGLE) as-of 2026-12-23T13:00:38Z
- session: O 3616.1001 H 3628.6001 L 3596.5 · gap +8.8
- prior: H 3646.3999 L 3583.8999 C 3607.3
- basis: bars (`yahoo:GC=F:1d`) run +13.8201 (+38.4 bps) vs anchor
- ATR14: 97.9406 pts (2.709%) · RSI14: 40.1
- EMA: bearish stack (9<20<50)
- MACD: bearish (hist -0.0401)
- VWAP (UTC day): 3615.8421 — price below
- ⚠ FALLBACK: bars are GC=F futures ~156 bps above spot. ATR/RSI/MACD transfer across the basis; bar-derived LEVELS do not — do not read them as spot levels

## NAS100 — RE_ANCHOR
- price: **27528.2559** (STALE) as-of 2026-12-22T21:00:00Z
- session: O 27916.1699 H 28038.5996 L 27682.3105 · gap +89.4102
- prior: H 27838.7891 L 27245.5293 C 27826.7598
- ATR14: 696.4672 pts (2.496%) · RSI14: 56.48
- EMA: mixed / no clean stack
- MACD: bullish (hist 225.9354)
- VWAP (session): 27427.6378 — price above
- OR15: 27425.002–27545.666
- ⚠ US equities closed — outside 13:30–20:00 UTC (now 13:01)

## BTCUSD — MAP_ONLY
- price: **47212.06** (SINGLE) as-of 2026-12-23T13:01:03Z

## Data gaps

- `XAUUSD` **quote** — mt5:XAUUSDm:tick is 208323 min old — excluded from anchor
- `XAUUSD` **quote[2]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **daily bars[0]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **proxy check** — https://api.binance.com/api/v3/ticker/price?symbol=XAUTUSDT -> HTTP 451
- `XAUUSD` **opening_range_15m** — no session open to anchor to (utc_day)
- `NAS100` **quote** — mt5:USTECm:tick is 208326 min old — excluded from anchor
- `NAS100` **quote** — cnbc:NDX:quote is 1021 min old — excluded from anchor
- `NAS100` **price_freshness** — US equities closed — outside 13:30–20:00 UTC (now 13:01)
- `BTCUSD` **quote[0]** — https://api.binance.com/api/v3/ticker/price?symbol=BTCUSDT -> HTTP 451
- `BTCUSD` **quote** — mt5:BTCUSDm:tick is 206215 min old — excluded from anchor
- `BTCUSD` **daily bars[0]** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=1d&limit=200 -> HTTP 451
- `BTCUSD` **intraday bars** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=5m&limit=288 -> HTTP 451
- `BTCUSD` **session** — no daily bars — levels and indicators unavailable
- `BTCUSD` **vwap** — no intraday source — VWAP and OR unavailable

## Warnings

- XAUUSD: primary bar source failed, using fallback yahoo:GC=F:1d
