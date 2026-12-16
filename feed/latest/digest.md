# Feed digest — 2026-12-16T21:35:14Z

**Desk grade: RE_ANCHOR** (schema v1, run `20261216T213514Z`)

> Feed is corroboration. The live broker print remains primary truth (playbook §2b).

## XAUUSD — MAP_ONLY
- price: **3659.0701** (SINGLE) as-of 2026-12-16T21:35:06Z
- session: O 3725.0 H 3727.2 L 3632.7 · gap -13.1001
- prior: H 3748.2 L 3673.3 C 3738.1001
- basis: bars (`yahoo:GC=F:1d`) run +18.53 (+50.6 bps) vs anchor
- ATR14: 110.2742 pts (2.999%) · RSI14: 41.49
- EMA: bearish stack (9<20<50)
- MACD: bullish (hist 14.5915)
- VWAP (UTC day): 3670.4858 — price above
- ⚠ FALLBACK: bars are GC=F futures ~156 bps above spot. ATR/RSI/MACD transfer across the basis; bar-derived LEVELS do not — do not read them as spot levels

## NAS100 — RE_ANCHOR
- price: **26252.682** (STALE) as-of 2026-12-16T21:35:15Z
- session: O 26119.0957 H 26359.293 L 25786.4805 · gap +390.6152
- prior: H 26245.0195 L 25725.8594 C 25728.4805
- basis: bars (`yahoo:^NDX:1d`) run -0.0004 (-0.0 bps) vs anchor
- ATR14: 699.8244 pts (2.666%) · RSI14: 44.12
- EMA: bearish stack (9<20<50)
- MACD: bearish (hist -2.0645)
- VWAP (session): 26044.0264 — price above
- OR15: 26015.834–26125.5781
- ⚠ US equities closed — outside 13:30–20:00 UTC (now 21:35)

## BTCUSD — MAP_ONLY
- price: **43949.78** (SINGLE) as-of 2026-12-16T21:35:16Z

## Data gaps

- `XAUUSD` **quote** — mt5:XAUUSDm:tick is 198757 min old — excluded from anchor
- `XAUUSD` **quote[2]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **daily bars[0]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **proxy check** — https://api.binance.com/api/v3/ticker/price?symbol=XAUTUSDT -> HTTP 451
- `XAUUSD` **opening_range_15m** — no session open to anchor to (utc_day)
- `NAS100` **quote** — mt5:USTECm:tick is 198760 min old — excluded from anchor
- `NAS100` **price_freshness** — US equities closed — outside 13:30–20:00 UTC (now 21:35)
- `BTCUSD` **quote[0]** — https://api.binance.com/api/v3/ticker/price?symbol=BTCUSDT -> HTTP 451
- `BTCUSD` **quote** — mt5:BTCUSDm:tick is 196649 min old — excluded from anchor
- `BTCUSD` **daily bars[0]** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=1d&limit=200 -> HTTP 451
- `BTCUSD` **intraday bars** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=5m&limit=288 -> HTTP 451
- `BTCUSD` **session** — no daily bars — levels and indicators unavailable
- `BTCUSD` **vwap** — no intraday source — VWAP and OR unavailable

## Warnings

- XAUUSD: primary bar source failed, using fallback yahoo:GC=F:1d
