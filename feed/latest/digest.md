# Feed digest — 2026-12-22T02:09:08Z

**Desk grade: RE_ANCHOR** (schema v1, run `20261222T020908Z`)

> Feed is corroboration. The live broker print remains primary truth (playbook §2b).

## XAUUSD — MAP_ONLY
- price: **3614.1001** (SINGLE) as-of 2026-12-22T02:09:05Z
- session: O 3635.6001 H 3646.3999 L 3621.3999 · gap -42.2998
- prior: H 3731.8 L 3644.2 C 3677.8999
- basis: bars (`yahoo:GC=F:1d`) run +15.7998 (+43.7 bps) vs anchor
- ATR14: 104.4996 pts (2.879%) · RSI14: 40.65
- EMA: bearish stack (9<20<50)
- MACD: bullish (hist 5.8438)
- VWAP (UTC day): 3630.1252 — price below
- ⚠ FALLBACK: bars are GC=F futures ~156 bps above spot. ATR/RSI/MACD transfer across the basis; bar-derived LEVELS do not — do not read them as spot levels

## NAS100 — RE_ANCHOR
- price: **27897.916** (STALE) as-of 2026-12-21T21:00:00Z
- session: O 27916.1699 H 28038.5957 L 27682.3125 · gap +89.4102
- prior: H 27838.7891 L 27245.5293 C 27826.7598
- ATR14: 696.4742 pts (2.497%) · RSI14: 56.47
- EMA: mixed / no clean stack
- MACD: bullish (hist 225.9296)
- VWAP (session): 27791.0831 — price above
- OR15: 27828.3613–28036.4668
- ⚠ US equities closed — outside 13:30–20:00 UTC (now 02:09)

## BTCUSD — MAP_ONLY
- price: **45051.0** (SINGLE) as-of 2026-12-22T02:09:09Z

## Data gaps

- `XAUUSD` **quote** — mt5:XAUUSDm:tick is 206231 min old — excluded from anchor
- `XAUUSD` **quote[2]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **daily bars[0]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **proxy check** — https://api.binance.com/api/v3/ticker/price?symbol=XAUTUSDT -> HTTP 451
- `XAUUSD` **opening_range_15m** — no session open to anchor to (utc_day)
- `NAS100` **quote** — mt5:USTECm:tick is 206234 min old — excluded from anchor
- `NAS100` **quote** — cnbc:NDX:quote is 233 min old — excluded from anchor
- `NAS100` **price_freshness** — US equities closed — outside 13:30–20:00 UTC (now 02:09)
- `BTCUSD` **quote[0]** — https://api.binance.com/api/v3/ticker/price?symbol=BTCUSDT -> HTTP 451
- `BTCUSD` **quote** — mt5:BTCUSDm:tick is 204123 min old — excluded from anchor
- `BTCUSD` **daily bars[0]** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=1d&limit=200 -> HTTP 451
- `BTCUSD` **intraday bars** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=5m&limit=288 -> HTTP 451
- `BTCUSD` **session** — no daily bars — levels and indicators unavailable
- `BTCUSD` **vwap** — no intraday source — VWAP and OR unavailable

## Warnings

- XAUUSD: primary bar source failed, using fallback yahoo:GC=F:1d
