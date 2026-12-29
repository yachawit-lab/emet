# Feed digest — 2026-12-29T19:00:23Z

**Desk grade: MAP_ONLY** (schema v1, run `20261229T190023Z`)

> Feed is corroboration. The live broker print remains primary truth (playbook §2b).

## XAUUSD — MAP_ONLY
- price: **3546.2** (SINGLE) as-of 2026-12-29T18:59:54Z
- session: O 3609.2 H 3637.7 L 3557.3999 · gap +6.0999
- prior: H 3659.8999 L 3594.1001 C 3603.1001
- basis: bars (`yahoo:GC=F:1d`) run +12.0 (+33.8 bps) vs anchor
- ATR14: 93.7798 pts (2.636%) · RSI14: 37.31
- EMA: bearish stack (9<20<50)
- MACD: bearish (hist -3.4091)
- VWAP (UTC day): 3600.105 — price below
- ⚠ FALLBACK: bars are GC=F futures ~156 bps above spot. ATR/RSI/MACD transfer across the basis; bar-derived LEVELS do not — do not read them as spot levels

## NAS100 — MAP_ONLY
- price: **27758.128** (SINGLE) as-of 2026-12-29T19:00:24Z
- session: O 27864.5391 H 27943.498 L 27726.2383 · gap -60.0918
- prior: H 27949.2793 L 27651.7109 C 27924.6309
- basis: bars (`yahoo:^NDX:1d`) run -0.9425 (-0.3 bps) vs anchor
- ATR14: 594.186 pts (2.141%) · RSI14: 54.24
- EMA: mixed / no clean stack
- MACD: bullish (hist 204.289)
- VWAP (session): 27859.1217 — price below
- OR15: 27870.627–27943.498

## BTCUSD — MAP_ONLY
- price: **47918.07** (SINGLE) as-of 2026-12-29T19:00:24Z

## Data gaps

- `XAUUSD` **quote** — mt5:XAUUSDm:tick is 217322 min old — excluded from anchor
- `XAUUSD` **quote[2]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **daily bars[0]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **proxy check** — https://api.binance.com/api/v3/ticker/price?symbol=XAUTUSDT -> HTTP 451
- `XAUUSD` **opening_range_15m** — no session open to anchor to (utc_day)
- `NAS100` **quote** — mt5:USTECm:tick is 217325 min old — excluded from anchor
- `BTCUSD` **quote[0]** — https://api.binance.com/api/v3/ticker/price?symbol=BTCUSDT -> HTTP 451
- `BTCUSD` **quote** — mt5:BTCUSDm:tick is 215214 min old — excluded from anchor
- `BTCUSD` **daily bars[0]** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=1d&limit=200 -> HTTP 451
- `BTCUSD` **intraday bars** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=5m&limit=288 -> HTTP 451
- `BTCUSD` **session** — no daily bars — levels and indicators unavailable
- `BTCUSD` **vwap** — no intraday source — VWAP and OR unavailable

## Warnings

- XAUUSD: primary bar source failed, using fallback yahoo:GC=F:1d
