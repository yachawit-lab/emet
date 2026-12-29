# Feed digest — 2026-12-29T14:28:09Z

**Desk grade: RE_ANCHOR** (schema v1, run `20261229T142809Z`)

> Feed is corroboration. The live broker print remains primary truth (playbook §2b).

## XAUUSD — MAP_ONLY
- price: **3589.0901** (SINGLE) as-of 2026-12-29T14:27:53Z
- session: O 3609.2 H 3637.7 L 3594.7 · gap +6.0999
- prior: H 3659.8999 L 3594.1001 C 3603.1001
- basis: bars (`yahoo:GC=F:1d`) run +12.3098 (+34.3 bps) vs anchor
- ATR14: 91.1156 pts (2.53%) · RSI14: 39.94
- EMA: bearish stack (9<20<50)
- MACD: bearish (hist -0.6521)
- VWAP (UTC day): 3616.0603 — price below
- ⚠ FALLBACK: bars are GC=F futures ~156 bps above spot. ATR/RSI/MACD transfer across the basis; bar-derived LEVELS do not — do not read them as spot levels

## NAS100 — RE_ANCHOR
- price: **27924.6348** (STALE) as-of 2026-12-28T21:00:00Z
- session: O 27814.0293 H 27949.2793 L 27651.7109 · gap -189.4805
- prior: H 28118.4492 L 27938.3398 C 28003.5098
- ATR14: 623.1803 pts (2.232%) · RSI14: 55.96
- EMA: mixed / no clean stack
- MACD: bullish (hist 233.61)
- VWAP (session): 27796.3887 — price above
- OR15: 27652.627–27815.5215

## BTCUSD — MAP_ONLY
- price: **48314.37** (SINGLE) as-of 2026-12-29T14:28:11Z

## Data gaps

- `XAUUSD` **quote** — mt5:XAUUSDm:tick is 217050 min old — excluded from anchor
- `XAUUSD` **quote[2]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **daily bars[0]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **proxy check** — https://api.binance.com/api/v3/ticker/price?symbol=XAUTUSDT -> HTTP 451
- `XAUUSD` **opening_range_15m** — no session open to anchor to (utc_day)
- `NAS100` **quote** — mt5:USTECm:tick is 217053 min old — excluded from anchor
- `NAS100` **quote** — cnbc:NDX:quote is 1108 min old — excluded from anchor
- `BTCUSD` **quote[0]** — https://api.binance.com/api/v3/ticker/price?symbol=BTCUSDT -> HTTP 451
- `BTCUSD` **quote** — mt5:BTCUSDm:tick is 214942 min old — excluded from anchor
- `BTCUSD` **daily bars[0]** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=1d&limit=200 -> HTTP 451
- `BTCUSD` **intraday bars** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=5m&limit=288 -> HTTP 451
- `BTCUSD` **session** — no daily bars — levels and indicators unavailable
- `BTCUSD` **vwap** — no intraday source — VWAP and OR unavailable

## Warnings

- XAUUSD: primary bar source failed, using fallback yahoo:GC=F:1d
