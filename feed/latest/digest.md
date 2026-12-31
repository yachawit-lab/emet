# Feed digest — 2026-12-31T13:50:16Z

**Desk grade: RE_ANCHOR** (schema v1, run `20261231T135016Z`)

> Feed is corroboration. The live broker print remains primary truth (playbook §2b).

## XAUUSD — MAP_ONLY
- price: **3565.02** (SINGLE) as-of 2026-12-31T13:49:57Z
- session: O 0.0 H 0.0 L 0.0 · gap -3533.6001
- prior: H 3583.0 L 3524.7 C 3533.6001
- basis: bars (`yahoo:GC=F:1d`) run -1.02 (-2.9 bps) vs anchor
- ATR14: 337.5711 pts (9.472%) · RSI14: 38.99
- EMA: bearish stack (9<20<50)
- MACD: bearish (hist -5.2717)
- ⚠ FALLBACK: bars are GC=F futures ~156 bps above spot. ATR/RSI/MACD transfer across the basis; bar-derived LEVELS do not — do not read them as spot levels

## NAS100 — RE_ANCHOR
- price: **27555.1836** (STALE) as-of 2026-12-30T21:00:00Z
- session: O 27832.7305 H 27887.6406 L 27374.3496 · gap +76.9609
- prior: H 27943.5 L 27697.7598 C 27755.7695
- ATR14: 590.297 pts (2.142%) · RSI14: 52.16
- EMA: mixed / no clean stack
- MACD: bullish (hist 162.9695)
- VWAP (session): 27635.7162 — price below
- OR15: 27774.2949–27864.3047

## BTCUSD — MAP_ONLY
- price: **50900.58** (SINGLE) as-of 2026-12-31T13:50:17Z

## Data gaps

- `XAUUSD` **quote** — mt5:XAUUSDm:tick is 219892 min old — excluded from anchor
- `XAUUSD` **quote[2]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **daily bars[0]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **intraday bars** — yahoo: unexpected payload for GC=F: 'timestamp'
- `XAUUSD` **proxy check** — https://api.binance.com/api/v3/ticker/price?symbol=XAUTUSDT -> HTTP 451
- `XAUUSD` **vwap** — no intraday source — VWAP and OR unavailable
- `NAS100` **quote** — mt5:USTECm:tick is 219895 min old — excluded from anchor
- `NAS100` **quote** — cnbc:NDX:quote is 1070 min old — excluded from anchor
- `BTCUSD` **quote[0]** — https://api.binance.com/api/v3/ticker/price?symbol=BTCUSDT -> HTTP 451
- `BTCUSD` **quote** — mt5:BTCUSDm:tick is 217784 min old — excluded from anchor
- `BTCUSD` **daily bars[0]** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=1d&limit=200 -> HTTP 451
- `BTCUSD` **intraday bars** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=5m&limit=288 -> HTTP 451
- `BTCUSD` **session** — no daily bars — levels and indicators unavailable
- `BTCUSD` **vwap** — no intraday source — VWAP and OR unavailable

## Warnings

- XAUUSD: primary bar source failed, using fallback yahoo:GC=F:1d
