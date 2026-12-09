# Feed digest — 2026-12-09T04:47:16Z

**Desk grade: RE_ANCHOR** (schema v1, run `20261209T044716Z`)

> Feed is corroboration. The live broker print remains primary truth (playbook §2b).

## XAUUSD — MAP_ONLY
- price: **3782.4299** (SINGLE) as-of 2026-12-09T04:46:57Z
- session: O 3784.1001 H 3809.2 L 3760.5 · gap -13.0
- prior: H 3826.3 L 3778.8999 C 3797.1001
- basis: bars (`yahoo:GC=F:1d`) run +25.6702 (+67.9 bps) vs anchor
- ATR14: 105.5982 pts (2.773%) · RSI14: 49.51
- EMA: bearish stack (9<20<50)
- MACD: bullish (hist 32.6851)
- VWAP (UTC day): 3784.7657 — price above
- ⚠ FALLBACK: bars are GC=F futures ~156 bps above spot. ATR/RSI/MACD transfer across the basis; bar-derived LEVELS do not — do not read them as spot levels

## NAS100 — RE_ANCHOR
- price: **26691.377** (STALE) as-of 2026-12-08T21:00:00Z
- session: O 26560.375 H 26785.7168 L 26456.166 · gap +106.1953
- prior: H 26635.7305 L 26342.6504 C 26454.1797
- ATR14: 716.2067 pts (2.683%) · RSI14: 44.38
- EMA: bearish stack (9<20<50)
- MACD: bullish (hist 98.2864)
- VWAP (session): 26606.9971 — price above
- OR15: 26523.9902–26696.8203
- ⚠ US equities closed — outside 13:30–20:00 UTC (now 04:47)

## BTCUSD — MAP_ONLY
- price: **47429.33** (SINGLE) as-of 2026-12-09T04:47:17Z

## Data gaps

- `XAUUSD` **quote** — mt5:XAUUSDm:tick is 187669 min old — excluded from anchor
- `XAUUSD` **quote[2]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **daily bars[0]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **proxy check** — https://api.binance.com/api/v3/ticker/price?symbol=XAUTUSDT -> HTTP 451
- `XAUUSD` **opening_range_15m** — no session open to anchor to (utc_day)
- `NAS100` **quote** — mt5:USTECm:tick is 187672 min old — excluded from anchor
- `NAS100` **quote** — cnbc:NDX:quote is 391 min old — excluded from anchor
- `NAS100` **price_freshness** — US equities closed — outside 13:30–20:00 UTC (now 04:47)
- `BTCUSD` **quote[0]** — https://api.binance.com/api/v3/ticker/price?symbol=BTCUSDT -> HTTP 451
- `BTCUSD` **quote** — mt5:BTCUSDm:tick is 185561 min old — excluded from anchor
- `BTCUSD` **daily bars[0]** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=1d&limit=200 -> HTTP 451
- `BTCUSD` **intraday bars** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=5m&limit=288 -> HTTP 451
- `BTCUSD` **session** — no daily bars — levels and indicators unavailable
- `BTCUSD` **vwap** — no intraday source — VWAP and OR unavailable

## Warnings

- XAUUSD: primary bar source failed, using fallback yahoo:GC=F:1d
