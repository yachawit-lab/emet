# Feed digest — 2026-12-31T20:42:48Z

**Desk grade: RE_ANCHOR** (schema v1, run `20261231T204248Z`)

> Feed is corroboration. The live broker print remains primary truth (playbook §2b).

## XAUUSD — MAP_ONLY
- price: **3574.1399** (SINGLE) as-of 2026-12-31T20:42:28Z
- session: O 0.0 H 0.0 L 0.0 · gap -3533.6001
- prior: H 3583.0 L 3524.7 C 3533.6001
- basis: bars (`yahoo:GC=F:1d`) run +13.6601 (+38.2 bps) vs anchor
- ATR14: 337.5711 pts (9.409%) · RSI14: 41.25
- EMA: bearish stack (9<20<50)
- MACD: bearish (hist -3.7528)
- ⚠ FALLBACK: bars are GC=F futures ~156 bps above spot. ATR/RSI/MACD transfer across the basis; bar-derived LEVELS do not — do not read them as spot levels

## NAS100 — RE_ANCHOR
- price: **27236.547** (STALE) as-of 2026-12-31T20:42:49Z
- session: O 27521.291 H 27536.7168 L 27027.9375 · gap -33.8887
- prior: H 27887.6406 L 27374.3496 C 27555.1797
- basis: bars (`yahoo:^NDX:1d`) run +0.0565 (+0.0 bps) vs anchor
- ATR14: 585.7931 pts (2.151%) · RSI14: 48.97
- EMA: mixed / no clean stack
- MACD: bullish (hist 108.6076)
- VWAP (session): 27212.7369 — price below
- OR15: 27342.7754–27533.1445
- ⚠ US equities closed — outside 13:30–20:00 UTC (now 20:42)

## BTCUSD — MAP_ONLY
- price: **49201.42** (SINGLE) as-of 2026-12-31T20:42:49Z

## Data gaps

- `XAUUSD` **quote** — mt5:XAUUSDm:tick is 220305 min old — excluded from anchor
- `XAUUSD` **quote[2]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **daily bars[0]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **intraday bars** — yahoo: unexpected payload for GC=F: 'timestamp'
- `XAUUSD` **proxy check** — https://api.binance.com/api/v3/ticker/price?symbol=XAUTUSDT -> HTTP 451
- `XAUUSD` **vwap** — no intraday source — VWAP and OR unavailable
- `NAS100` **quote** — mt5:USTECm:tick is 220308 min old — excluded from anchor
- `NAS100` **price_freshness** — US equities closed — outside 13:30–20:00 UTC (now 20:42)
- `BTCUSD` **quote[0]** — https://api.binance.com/api/v3/ticker/price?symbol=BTCUSDT -> HTTP 451
- `BTCUSD` **quote** — mt5:BTCUSDm:tick is 218197 min old — excluded from anchor
- `BTCUSD` **daily bars[0]** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=1d&limit=200 -> HTTP 451
- `BTCUSD` **intraday bars** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=5m&limit=288 -> HTTP 451
- `BTCUSD` **session** — no daily bars — levels and indicators unavailable
- `BTCUSD` **vwap** — no intraday source — VWAP and OR unavailable

## Warnings

- XAUUSD: primary bar source failed, using fallback yahoo:GC=F:1d
