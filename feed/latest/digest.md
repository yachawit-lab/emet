# Feed digest — 2026-12-28T21:39:13Z

**Desk grade: RE_ANCHOR** (schema v1, run `20261228T213913Z`)

> Feed is corroboration. The live broker print remains primary truth (playbook §2b).

## XAUUSD — MAP_ONLY
- price: **3592.8601** (SINGLE) as-of 2026-12-28T21:38:52Z
- session: O 3659.7 H 3659.8999 L 3594.1001 · gap +13.0
- prior: H 3677.6001 L 3621.3999 C 3646.7
- basis: bars (`yahoo:GC=F:1d`) run +14.4399 (+40.2 bps) vs anchor
- ATR14: 94.8168 pts (2.628%) · RSI14: 40.31
- EMA: bearish stack (9<20<50)
- MACD: bullish (hist 0.1639)
- VWAP (UTC day): 3611.9251 — price below
- ⚠ FALLBACK: bars are GC=F futures ~156 bps above spot. ATR/RSI/MACD transfer across the basis; bar-derived LEVELS do not — do not read them as spot levels

## NAS100 — RE_ANCHOR
- price: **27924.635** (STALE) as-of 2026-12-28T21:39:14Z
- session: O 27814.0273 H 27949.2773 L 27651.709 · gap -189.4824
- prior: H 28118.4492 L 27938.3398 C 28003.5098
- basis: bars (`yahoo:^NDX:1d`) run -0.0002 (-0.0 bps) vs anchor
- ATR14: 623.1804 pts (2.232%) · RSI14: 55.96
- EMA: mixed / no clean stack
- MACD: bullish (hist 233.6103)
- VWAP (session): 27795.6836 — price above
- OR15: 27652.627–27815.5215
- ⚠ US equities closed — outside 13:30–20:00 UTC (now 21:39)

## BTCUSD — MAP_ONLY
- price: **48688.4** (SINGLE) as-of 2026-12-28T21:39:15Z

## Data gaps

- `XAUUSD` **quote** — mt5:XAUUSDm:tick is 216041 min old — excluded from anchor
- `XAUUSD` **quote[2]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **daily bars[0]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **proxy check** — https://api.binance.com/api/v3/ticker/price?symbol=XAUTUSDT -> HTTP 451
- `XAUUSD` **opening_range_15m** — no session open to anchor to (utc_day)
- `NAS100` **quote** — mt5:USTECm:tick is 216044 min old — excluded from anchor
- `NAS100` **price_freshness** — US equities closed — outside 13:30–20:00 UTC (now 21:39)
- `BTCUSD` **quote[0]** — https://api.binance.com/api/v3/ticker/price?symbol=BTCUSDT -> HTTP 451
- `BTCUSD` **quote** — mt5:BTCUSDm:tick is 213933 min old — excluded from anchor
- `BTCUSD` **daily bars[0]** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=1d&limit=200 -> HTTP 451
- `BTCUSD` **intraday bars** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=5m&limit=288 -> HTTP 451
- `BTCUSD` **session** — no daily bars — levels and indicators unavailable
- `BTCUSD` **vwap** — no intraday source — VWAP and OR unavailable

## Warnings

- XAUUSD: primary bar source failed, using fallback yahoo:GC=F:1d
