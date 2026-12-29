# Feed digest — 2026-12-29T02:57:51Z

**Desk grade: RE_ANCHOR** (schema v1, run `20261229T025751Z`)

> Feed is corroboration. The live broker print remains primary truth (playbook §2b).

## XAUUSD — MAP_ONLY
- price: **3605.3201** (SINGLE) as-of 2026-12-29T02:57:22Z
- session: O 3609.2 H 3628.0 L 3605.5 · gap +6.0999
- prior: H 3659.8999 L 3594.1001 C 3603.1001
- basis: bars (`yahoo:GC=F:1d`) run +18.6799 (+51.8 bps) vs anchor
- ATR14: 89.8227 pts (2.479%) · RSI14: 42.04
- EMA: bearish stack (9<20<50)
- MACD: bullish (hist 0.7901)
- VWAP (UTC day): 3618.4527 — price above
- ⚠ FALLBACK: bars are GC=F futures ~156 bps above spot. ATR/RSI/MACD transfer across the basis; bar-derived LEVELS do not — do not read them as spot levels

## NAS100 — RE_ANCHOR
- price: **27924.6348** (STALE) as-of 2026-12-28T21:00:00Z
- session: O 27814.0273 H 27949.2773 L 27651.709 · gap -189.4824
- prior: H 28118.4492 L 27938.3398 C 28003.5098
- ATR14: 623.1804 pts (2.232%) · RSI14: 55.96
- EMA: mixed / no clean stack
- MACD: bullish (hist 233.6103)
- VWAP (session): 27796.3887 — price above
- OR15: 27652.627–27815.5215
- ⚠ US equities closed — outside 13:30–20:00 UTC (now 02:57)

## BTCUSD — MAP_ONLY
- price: **48803.37** (SINGLE) as-of 2026-12-29T02:57:53Z

## Data gaps

- `XAUUSD` **quote** — mt5:XAUUSDm:tick is 216360 min old — excluded from anchor
- `XAUUSD` **quote[2]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **daily bars[0]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **proxy check** — https://api.binance.com/api/v3/ticker/price?symbol=XAUTUSDT -> HTTP 451
- `XAUUSD` **opening_range_15m** — no session open to anchor to (utc_day)
- `NAS100` **quote** — mt5:USTECm:tick is 216363 min old — excluded from anchor
- `NAS100` **quote** — cnbc:NDX:quote is 282 min old — excluded from anchor
- `NAS100` **price_freshness** — US equities closed — outside 13:30–20:00 UTC (now 02:57)
- `BTCUSD` **quote[0]** — https://api.binance.com/api/v3/ticker/price?symbol=BTCUSDT -> HTTP 451
- `BTCUSD` **quote** — mt5:BTCUSDm:tick is 214252 min old — excluded from anchor
- `BTCUSD` **daily bars[0]** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=1d&limit=200 -> HTTP 451
- `BTCUSD` **intraday bars** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=5m&limit=288 -> HTTP 451
- `BTCUSD` **session** — no daily bars — levels and indicators unavailable
- `BTCUSD` **vwap** — no intraday source — VWAP and OR unavailable

## Warnings

- XAUUSD: primary bar source failed, using fallback yahoo:GC=F:1d
