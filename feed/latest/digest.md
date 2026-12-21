# Feed digest — 2026-12-21T21:51:43Z

**Desk grade: RE_ANCHOR** (schema v1, run `20261221T215143Z`)

> Feed is corroboration. The live broker print remains primary truth (playbook §2b).

## XAUUSD — MAP_ONLY
- price: **3617.6399** (SINGLE) as-of 2026-12-21T21:51:35Z
- session: O 3677.8999 H 3708.0 L 3629.1001 · gap +0.0
- prior: H 3731.8 L 3644.2 C 3677.8999
- basis: bars (`yahoo:GC=F:1d`) run +16.4602 (+45.5 bps) vs anchor
- ATR14: 106.0996 pts (2.92%) · RSI14: 40.88
- EMA: bearish stack (9<20<50)
- MACD: bullish (hist 6.1118)
- VWAP (UTC day): 3655.1987 — price below
- ⚠ FALLBACK: bars are GC=F futures ~156 bps above spot. ATR/RSI/MACD transfer across the basis; bar-derived LEVELS do not — do not read them as spot levels

## NAS100 — RE_ANCHOR
- price: **27897.916** (STALE) as-of 2026-12-21T21:51:41Z
- session: O 27916.1699 H 28038.5957 L 27682.3125 · gap +89.4102
- prior: H 27838.7891 L 27245.5293 C 27826.7598
- basis: bars (`yahoo:^NDX:1d`) run +0.0 (+0.0 bps) vs anchor
- ATR14: 696.4742 pts (2.497%) · RSI14: 56.47
- EMA: mixed / no clean stack
- MACD: bullish (hist 225.9296)
- VWAP (session): 27801.6889 — price above
- OR15: 27828.3613–28036.4668
- ⚠ US equities closed — outside 13:30–20:00 UTC (now 21:51)

## BTCUSD — MAP_ONLY
- price: **44853.85** (SINGLE) as-of 2026-12-21T21:51:44Z

## Data gaps

- `XAUUSD` **quote** — mt5:XAUUSDm:tick is 205974 min old — excluded from anchor
- `XAUUSD` **quote[2]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **daily bars[0]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **proxy check** — https://api.binance.com/api/v3/ticker/price?symbol=XAUTUSDT -> HTTP 451
- `XAUUSD` **opening_range_15m** — no session open to anchor to (utc_day)
- `NAS100` **quote** — mt5:USTECm:tick is 205977 min old — excluded from anchor
- `NAS100` **price_freshness** — US equities closed — outside 13:30–20:00 UTC (now 21:51)
- `BTCUSD` **quote[0]** — https://api.binance.com/api/v3/ticker/price?symbol=BTCUSDT -> HTTP 451
- `BTCUSD` **quote** — mt5:BTCUSDm:tick is 203866 min old — excluded from anchor
- `BTCUSD` **daily bars[0]** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=1d&limit=200 -> HTTP 451
- `BTCUSD` **intraday bars** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=5m&limit=288 -> HTTP 451
- `BTCUSD` **session** — no daily bars — levels and indicators unavailable
- `BTCUSD` **vwap** — no intraday source — VWAP and OR unavailable

## Warnings

- XAUUSD: primary bar source failed, using fallback yahoo:GC=F:1d
