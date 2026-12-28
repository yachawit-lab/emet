# Feed digest — 2026-12-28T23:32:06Z

**Desk grade: RE_ANCHOR** (schema v1, run `20261228T233206Z`)

> Feed is corroboration. The live broker print remains primary truth (playbook §2b).

## XAUUSD — MAP_ONLY
- price: **3602.1299** (SINGLE) as-of 2026-12-28T23:31:52Z
- session: O 3609.2 H 3610.2 L 3605.5 · gap -37.5
- prior: H 3677.6001 L 3621.3999 C 3646.7
- basis: bars (`yahoo:GC=F:1d`) run +7.6701 (+21.3 bps) vs anchor
- ATR14: 93.0596 pts (2.578%) · RSI14: 40.46
- EMA: bearish stack (9<20<50)
- MACD: bullish (hist 0.3235)
- VWAP (UTC day): 3611.8713 — price below
- ⚠ FALLBACK: bars are GC=F futures ~156 bps above spot. ATR/RSI/MACD transfer across the basis; bar-derived LEVELS do not — do not read them as spot levels

## NAS100 — RE_ANCHOR
- price: **27924.6348** (STALE) as-of 2026-12-28T21:00:00Z
- session: O 27814.0273 H 27949.2773 L 27651.709 · gap -189.4824
- prior: H 28118.4492 L 27938.3398 C 28003.5098
- ATR14: 623.1804 pts (2.232%) · RSI14: 55.96
- EMA: mixed / no clean stack
- MACD: bullish (hist 233.6103)
- VWAP (session): 27795.6836 — price above
- OR15: 27652.627–27815.5215
- ⚠ US equities closed — outside 13:30–20:00 UTC (now 23:32)

## BTCUSD — MAP_ONLY
- price: **49015.22** (SINGLE) as-of 2026-12-28T23:32:08Z

## Data gaps

- `XAUUSD` **quote** — mt5:XAUUSDm:tick is 216154 min old — excluded from anchor
- `XAUUSD` **quote[2]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **daily bars[0]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **proxy check** — https://api.binance.com/api/v3/ticker/price?symbol=XAUTUSDT -> HTTP 451
- `XAUUSD` **opening_range_15m** — no session open to anchor to (utc_day)
- `NAS100` **quote** — mt5:USTECm:tick is 216157 min old — excluded from anchor
- `NAS100` **quote** — cnbc:NDX:quote is 76 min old — excluded from anchor
- `NAS100` **price_freshness** — US equities closed — outside 13:30–20:00 UTC (now 23:32)
- `BTCUSD` **quote[0]** — https://api.binance.com/api/v3/ticker/price?symbol=BTCUSDT -> HTTP 451
- `BTCUSD` **quote** — mt5:BTCUSDm:tick is 214046 min old — excluded from anchor
- `BTCUSD` **daily bars[0]** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=1d&limit=200 -> HTTP 451
- `BTCUSD` **intraday bars** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=5m&limit=288 -> HTTP 451
- `BTCUSD` **session** — no daily bars — levels and indicators unavailable
- `BTCUSD` **vwap** — no intraday source — VWAP and OR unavailable

## Warnings

- XAUUSD: primary bar source failed, using fallback yahoo:GC=F:1d
