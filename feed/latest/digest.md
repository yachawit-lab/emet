# Feed digest — 2026-12-16T09:11:28Z

**Desk grade: RE_ANCHOR** (schema v1, run `20261216T091128Z`)

> Feed is corroboration. The live broker print remains primary truth (playbook §2b).

## XAUUSD — MAP_ONLY
- price: **3661.29** (SINGLE) as-of 2026-12-16T09:11:04Z
- session: O 3725.0 H 3727.2 L 3682.8 · gap -13.1001
- prior: H 3748.2 L 3673.3 C 3738.1001
- basis: bars (`yahoo:GC=F:1d`) run +24.1099 (+65.9 bps) vs anchor
- ATR14: 106.6957 pts (2.895%) · RSI14: 41.97
- EMA: bearish stack (9<20<50)
- MACD: bullish (hist 15.0892)
- VWAP (UTC day): 3702.66 — price below
- ⚠ FALLBACK: bars are GC=F futures ~156 bps above spot. ATR/RSI/MACD transfer across the basis; bar-derived LEVELS do not — do not read them as spot levels

## NAS100 — RE_ANCHOR
- price: **25728.4785** (STALE) as-of 2026-12-15T21:00:00Z
- session: O 26348.9902 H 26700.7207 L 25947.6094 · gap +36.1406
- prior: H 26496.6094 L 25946.8301 C 26312.8496
- ATR14: 719.4372 pts (2.772%) · RSI14: 40.57
- EMA: bearish stack (9<20<50)
- MACD: bullish (hist 3.1839)
- VWAP (session): 26010.2011 — price below
- OR15: 26111.8262–26236.6465
- ⚠ US equities closed — outside 13:30–20:00 UTC (now 09:11)

## BTCUSD — MAP_ONLY
- price: **44055.86** (SINGLE) as-of 2026-12-16T09:11:29Z

## Data gaps

- `XAUUSD` **quote** — mt5:XAUUSDm:tick is 198013 min old — excluded from anchor
- `XAUUSD` **quote[2]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **daily bars[0]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **proxy check** — https://api.binance.com/api/v3/ticker/price?symbol=XAUTUSDT -> HTTP 451
- `XAUUSD` **opening_range_15m** — no session open to anchor to (utc_day)
- `NAS100` **quote** — mt5:USTECm:tick is 198016 min old — excluded from anchor
- `NAS100` **quote** — cnbc:NDX:quote is 791 min old — excluded from anchor
- `NAS100` **price_freshness** — US equities closed — outside 13:30–20:00 UTC (now 09:11)
- `BTCUSD` **quote[0]** — https://api.binance.com/api/v3/ticker/price?symbol=BTCUSDT -> HTTP 451
- `BTCUSD` **quote** — mt5:BTCUSDm:tick is 195905 min old — excluded from anchor
- `BTCUSD` **daily bars[0]** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=1d&limit=200 -> HTTP 451
- `BTCUSD` **intraday bars** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=5m&limit=288 -> HTTP 451
- `BTCUSD` **session** — no daily bars — levels and indicators unavailable
- `BTCUSD` **vwap** — no intraday source — VWAP and OR unavailable

## Warnings

- XAUUSD: primary bar source failed, using fallback yahoo:GC=F:1d
