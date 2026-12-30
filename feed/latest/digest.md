# Feed digest — 2026-12-30T01:20:03Z

**Desk grade: RE_ANCHOR** (schema v1, run `20261230T012003Z`)

> Feed is corroboration. The live broker print remains primary truth (playbook §2b).

## XAUUSD — MAP_ONLY
- price: **3540.0801** (SINGLE) as-of 2026-12-30T01:19:54Z
- session: O 3558.7 H 3562.3999 L 3541.8 · gap -44.4001
- prior: H 3659.8999 L 3594.1001 C 3603.1001
- basis: bars (`yahoo:GC=F:1d`) run +8.1199 (+22.9 bps) vs anchor
- ATR14: 92.4227 pts (2.605%) · RSI14: 36.75
- EMA: bearish stack (9<20<50)
- MACD: bearish (hist -4.0472)
- VWAP (UTC day): 3551.9891 — price below
- ⚠ FALLBACK: bars are GC=F futures ~156 bps above spot. ATR/RSI/MACD transfer across the basis; bar-derived LEVELS do not — do not read them as spot levels

## NAS100 — RE_ANCHOR
- price: **27755.7695** (STALE) as-of 2026-12-29T21:00:00Z
- session: O 27864.5391 H 27943.498 L 27697.7637 · gap -60.0918
- prior: H 27949.2793 L 27651.7109 C 27924.6309
- ATR14: 596.2202 pts (2.148%) · RSI14: 54.22
- EMA: mixed / no clean stack
- MACD: bullish (hist 204.1893)
- VWAP (session): 27839.6603 — price below
- OR15: 27870.627–27943.498
- ⚠ US equities closed — outside 13:30–20:00 UTC (now 01:20)

## BTCUSD — MAP_ONLY
- price: **48038.48** (SINGLE) as-of 2026-12-30T01:20:05Z

## Data gaps

- `XAUUSD` **quote** — mt5:XAUUSDm:tick is 217702 min old — excluded from anchor
- `XAUUSD` **quote[2]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **daily bars[0]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **proxy check** — https://api.binance.com/api/v3/ticker/price?symbol=XAUTUSDT -> HTTP 451
- `XAUUSD` **opening_range_15m** — no session open to anchor to (utc_day)
- `NAS100` **quote** — mt5:USTECm:tick is 217705 min old — excluded from anchor
- `NAS100` **quote** — cnbc:NDX:quote is 184 min old — excluded from anchor
- `NAS100` **price_freshness** — US equities closed — outside 13:30–20:00 UTC (now 01:20)
- `BTCUSD` **quote[0]** — https://api.binance.com/api/v3/ticker/price?symbol=BTCUSDT -> HTTP 451
- `BTCUSD` **quote** — mt5:BTCUSDm:tick is 215594 min old — excluded from anchor
- `BTCUSD` **daily bars[0]** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=1d&limit=200 -> HTTP 451
- `BTCUSD` **intraday bars** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=5m&limit=288 -> HTTP 451
- `BTCUSD` **session** — no daily bars — levels and indicators unavailable
- `BTCUSD` **vwap** — no intraday source — VWAP and OR unavailable

## Warnings

- XAUUSD: primary bar source failed, using fallback yahoo:GC=F:1d
