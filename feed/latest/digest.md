# Feed digest — 2026-12-16T01:51:10Z

**Desk grade: RE_ANCHOR** (schema v1, run `20261216T015110Z`)

> Feed is corroboration. The live broker print remains primary truth (playbook §2b).

## XAUUSD — MAP_ONLY
- price: **3684.53** (SINGLE) as-of 2026-12-16T01:51:04Z
- session: O 3725.0 H 3727.2 L 3705.0 · gap +35.3999
- prior: H 3770.5 L 3675.8 C 3689.6001
- basis: bars (`yahoo:GC=F:1d`) run +22.67 (+61.5 bps) vs anchor
- ATR14: 107.9837 pts (2.913%) · RSI14: 42.91
- EMA: bearish stack (9<20<50)
- MACD: bullish (hist 17.5093)
- VWAP (UTC day): 3714.468 — price below
- ⚠ FALLBACK: bars are GC=F futures ~156 bps above spot. ATR/RSI/MACD transfer across the basis; bar-derived LEVELS do not — do not read them as spot levels

## NAS100 — RE_ANCHOR
- price: **25728.4785** (STALE) as-of 2026-12-15T21:00:00Z
- session: O 26196.8242 H 26245.0195 L 25725.8594 · gap +245.1934
- prior: H 26700.7207 L 25947.6094 C 25951.6309
- ATR14: 705.1317 pts (2.741%) · RSI14: 39.14
- EMA: bearish stack (9<20<50)
- MACD: bearish (hist -24.1224)
- VWAP (session): 26017.2129 — price below
- OR15: 26111.8262–26236.6465
- ⚠ US equities closed — outside 13:30–20:00 UTC (now 01:51)

## BTCUSD — MAP_ONLY
- price: **44475.88** (SINGLE) as-of 2026-12-16T01:51:11Z

## Data gaps

- `XAUUSD` **quote** — mt5:XAUUSDm:tick is 197573 min old — excluded from anchor
- `XAUUSD` **quote[2]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **daily bars[0]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **proxy check** — https://api.binance.com/api/v3/ticker/price?symbol=XAUTUSDT -> HTTP 451
- `XAUUSD` **opening_range_15m** — no session open to anchor to (utc_day)
- `NAS100` **quote** — mt5:USTECm:tick is 197576 min old — excluded from anchor
- `NAS100` **quote** — cnbc:NDX:quote is 215 min old — excluded from anchor
- `NAS100` **price_freshness** — US equities closed — outside 13:30–20:00 UTC (now 01:51)
- `BTCUSD` **quote[0]** — https://api.binance.com/api/v3/ticker/price?symbol=BTCUSDT -> HTTP 451
- `BTCUSD` **quote** — mt5:BTCUSDm:tick is 195465 min old — excluded from anchor
- `BTCUSD` **daily bars[0]** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=1d&limit=200 -> HTTP 451
- `BTCUSD` **intraday bars** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=5m&limit=288 -> HTTP 451
- `BTCUSD` **session** — no daily bars — levels and indicators unavailable
- `BTCUSD` **vwap** — no intraday source — VWAP and OR unavailable

## Warnings

- XAUUSD: primary bar source failed, using fallback yahoo:GC=F:1d
