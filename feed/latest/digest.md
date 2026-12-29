# Feed digest — 2026-12-29T20:40:24Z

**Desk grade: RE_ANCHOR** (schema v1, run `20261229T204024Z`)

> Feed is corroboration. The live broker print remains primary truth (playbook §2b).

## XAUUSD — MAP_ONLY
- price: **3543.54** (SINGLE) as-of 2026-12-29T20:40:24Z
- session: O 3609.2 H 3637.7 L 3550.2 · gap +6.0999
- prior: H 3659.8999 L 3594.1001 C 3603.1001
- basis: bars (`yahoo:GC=F:1d`) run +11.5601 (+32.6 bps) vs anchor
- ATR14: 94.2941 pts (2.652%) · RSI14: 37.13
- EMA: bearish stack (9<20<50)
- MACD: bearish (hist -3.6069)
- VWAP (UTC day): 3597.7766 — price below
- ⚠ FALLBACK: bars are GC=F futures ~156 bps above spot. ATR/RSI/MACD transfer across the basis; bar-derived LEVELS do not — do not read them as spot levels

## NAS100 — RE_ANCHOR
- price: **27750.062** (STALE) as-of 2026-12-29T20:40:24Z
- session: O 27864.5391 H 27943.498 L 27697.7637 · gap -60.0918
- prior: H 27949.2793 L 27651.7109 C 27924.6309
- basis: bars (`yahoo:^NDX:1d`) run +0.4575 (+0.2 bps) vs anchor
- ATR14: 596.2199 pts (2.148%) · RSI14: 54.17
- EMA: mixed / no clean stack
- MACD: bullish (hist 203.8636)
- VWAP (session): 27839.6603 — price below
- OR15: 27870.627–27943.498
- ⚠ US equities closed — outside 13:30–20:00 UTC (now 20:40)

## BTCUSD — MAP_ONLY
- price: **47861.57** (SINGLE) as-of 2026-12-29T20:40:25Z

## Data gaps

- `XAUUSD` **quote** — mt5:XAUUSDm:tick is 217422 min old — excluded from anchor
- `XAUUSD` **quote[2]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **daily bars[0]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **proxy check** — https://api.binance.com/api/v3/ticker/price?symbol=XAUTUSDT -> HTTP 451
- `XAUUSD` **opening_range_15m** — no session open to anchor to (utc_day)
- `NAS100` **quote** — mt5:USTECm:tick is 217425 min old — excluded from anchor
- `NAS100` **price_freshness** — US equities closed — outside 13:30–20:00 UTC (now 20:40)
- `BTCUSD` **quote[0]** — https://api.binance.com/api/v3/ticker/price?symbol=BTCUSDT -> HTTP 451
- `BTCUSD` **quote** — mt5:BTCUSDm:tick is 215314 min old — excluded from anchor
- `BTCUSD` **daily bars[0]** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=1d&limit=200 -> HTTP 451
- `BTCUSD` **intraday bars** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=5m&limit=288 -> HTTP 451
- `BTCUSD` **session** — no daily bars — levels and indicators unavailable
- `BTCUSD` **vwap** — no intraday source — VWAP and OR unavailable

## Warnings

- XAUUSD: primary bar source failed, using fallback yahoo:GC=F:1d
