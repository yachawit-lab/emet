# Feed digest — 2026-12-16T20:23:56Z

**Desk grade: RE_ANCHOR** (schema v1, run `20261216T202356Z`)

> Feed is corroboration. The live broker print remains primary truth (playbook §2b).

## XAUUSD — MAP_ONLY
- price: **3648.24** (SINGLE) as-of 2026-12-16T20:23:36Z
- session: O 3725.0 H 3727.2 L 3632.7 · gap -13.1001
- prior: H 3748.2 L 3673.3 C 3738.1001
- basis: bars (`yahoo:GC=F:1d`) run +14.76 (+40.5 bps) vs anchor
- ATR14: 110.2742 pts (3.01%) · RSI14: 40.6
- EMA: bearish stack (9<20<50)
- MACD: bullish (hist 13.6597)
- VWAP (UTC day): 3670.3982 — price below
- ⚠ FALLBACK: bars are GC=F futures ~156 bps above spot. ATR/RSI/MACD transfer across the basis; bar-derived LEVELS do not — do not read them as spot levels

## NAS100 — RE_ANCHOR
- price: **26328.13** (STALE) as-of 2026-12-16T20:23:57Z
- session: O 26119.0957 H 26343.4727 L 25786.4805 · gap +390.6152
- prior: H 26245.0195 L 25725.8594 C 25728.4805
- basis: bars (`yahoo:^NDX:1d`) run -0.0011 (-0.0 bps) vs anchor
- ATR14: 698.6931 pts (2.654%) · RSI14: 44.77
- EMA: bearish stack (9<20<50)
- MACD: bullish (hist 2.7451)
- VWAP (session): 26044.0264 — price above
- OR15: 26015.834–26125.5781
- ⚠ US equities closed — outside 13:30–20:00 UTC (now 20:23)

## BTCUSD — MAP_ONLY
- price: **43670.31** (SINGLE) as-of 2026-12-16T20:23:58Z

## Data gaps

- `XAUUSD` **quote** — mt5:XAUUSDm:tick is 198686 min old — excluded from anchor
- `XAUUSD` **quote[2]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **daily bars[0]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **proxy check** — https://api.binance.com/api/v3/ticker/price?symbol=XAUTUSDT -> HTTP 451
- `XAUUSD` **opening_range_15m** — no session open to anchor to (utc_day)
- `NAS100` **quote** — mt5:USTECm:tick is 198689 min old — excluded from anchor
- `NAS100` **price_freshness** — US equities closed — outside 13:30–20:00 UTC (now 20:23)
- `BTCUSD` **quote[0]** — https://api.binance.com/api/v3/ticker/price?symbol=BTCUSDT -> HTTP 451
- `BTCUSD` **quote** — mt5:BTCUSDm:tick is 196578 min old — excluded from anchor
- `BTCUSD` **daily bars[0]** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=1d&limit=200 -> HTTP 451
- `BTCUSD` **intraday bars** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=5m&limit=288 -> HTTP 451
- `BTCUSD` **session** — no daily bars — levels and indicators unavailable
- `BTCUSD` **vwap** — no intraday source — VWAP and OR unavailable

## Warnings

- XAUUSD: primary bar source failed, using fallback yahoo:GC=F:1d
