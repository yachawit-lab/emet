# Feed digest — 2026-12-10T21:54:06Z

**Desk grade: RE_ANCHOR** (schema v1, run `20261210T215406Z`)

> Feed is corroboration. The live broker print remains primary truth (playbook §2b).

## XAUUSD — MAP_ONLY
- price: **3682.0701** (SINGLE) as-of 2026-12-10T21:53:53Z
- session: O 3857.7 H 3867.1001 L 3703.6001 · gap +55.8999
- prior: H 3881.2 L 3740.0 C 3801.8
- basis: bars (`yahoo:GC=F:1d`) run +22.1299 (+60.1 bps) vs anchor
- ATR14: 115.8682 pts (3.128%) · RSI14: 42.58
- EMA: bearish stack (9<20<50)
- MACD: bullish (hist 26.5445)
- VWAP (UTC day): 3782.5993 — price below
- ⚠ FALLBACK: bars are GC=F futures ~156 bps above spot. ATR/RSI/MACD transfer across the basis; bar-derived LEVELS do not — do not read them as spot levels

## NAS100 — RE_ANCHOR
- price: **25980.116** (STALE) as-of 2026-12-10T21:54:07Z
- session: O 26588.4629 H 26994.9961 L 25946.6426 · gap -263.9766
- prior: H 26914.2598 L 26352.2695 C 26852.4395
- basis: bars (`yahoo:^NDX:1d`) run +0.0012 (+0.0 bps) vs anchor
- ATR14: 729.6974 pts (2.809%) · RSI14: 39.95
- EMA: bearish stack (9<20<50)
- MACD: bullish (hist 42.4556)
- VWAP (session): 26417.9072 — price below
- OR15: 26619.6562–26991.2852
- ⚠ US equities closed — outside 13:30–20:00 UTC (now 21:54)

## BTCUSD — MAP_ONLY
- price: **47299.03** (SINGLE) as-of 2026-12-10T21:54:08Z

## Data gaps

- `XAUUSD` **quote** — mt5:XAUUSDm:tick is 190136 min old — excluded from anchor
- `XAUUSD` **quote[2]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **daily bars[0]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **proxy check** — https://api.binance.com/api/v3/ticker/price?symbol=XAUTUSDT -> HTTP 451
- `XAUUSD` **opening_range_15m** — no session open to anchor to (utc_day)
- `NAS100` **quote** — mt5:USTECm:tick is 190139 min old — excluded from anchor
- `NAS100` **price_freshness** — US equities closed — outside 13:30–20:00 UTC (now 21:54)
- `BTCUSD` **quote[0]** — https://api.binance.com/api/v3/ticker/price?symbol=BTCUSDT -> HTTP 451
- `BTCUSD` **quote** — mt5:BTCUSDm:tick is 188028 min old — excluded from anchor
- `BTCUSD` **daily bars[0]** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=1d&limit=200 -> HTTP 451
- `BTCUSD` **intraday bars** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=5m&limit=288 -> HTTP 451
- `BTCUSD` **session** — no daily bars — levels and indicators unavailable
- `BTCUSD` **vwap** — no intraday source — VWAP and OR unavailable

## Warnings

- XAUUSD: primary bar source failed, using fallback yahoo:GC=F:1d
