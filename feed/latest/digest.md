# Feed digest — 2026-12-11T22:47:43Z

**Desk grade: RE_ANCHOR** (schema v1, run `20261211T224743Z`)

> Feed is corroboration. The live broker print remains primary truth (playbook §2b).

## XAUUSD — RE_ANCHOR
- price: **3731.4199** (STALE) as-of 2026-12-11T22:47:26Z
- session: O 3704.8999 H 3763.1001 L 3662.3 · gap -40.9001
- prior: H 3867.1001 L 3702.8999 C 3745.8
- basis: bars (`yahoo:GC=F:1d`) run +21.98 (+58.9 bps) vs anchor
- ATR14: 114.8373 pts (3.06%) · RSI14: 45.75
- EMA: bearish stack (9<20<50)
- MACD: bullish (hist 26.9958)
- VWAP (UTC day): 3723.8031 — price above
- ⚠ spot metals/FX closed — closed Friday 21:00 UTC
- ⚠ FALLBACK: bars are GC=F futures ~156 bps above spot. ATR/RSI/MACD transfer across the basis; bar-derived LEVELS do not — do not read them as spot levels

## NAS100 — RE_ANCHOR
- price: **26312.846** (STALE) as-of 2026-12-11T22:15:59Z
- session: O 26015.5078 H 26496.6055 L 25946.8301 · gap +35.3887
- prior: H 26995.0 L 25946.6406 C 25980.1191
- basis: bars (`yahoo:^NDX:1d`) run -0.0003 (-0.0 bps) vs anchor
- ATR14: 716.8495 pts (2.724%) · RSI14: 42.93
- EMA: bearish stack (9<20<50)
- MACD: bullish (hist 30.7705)
- VWAP (session): 26272.0366 — price above
- OR15: 25956.1523–26136.6953
- ⚠ US equities closed — outside 13:30–20:00 UTC (now 22:47)

## BTCUSD — MAP_ONLY
- price: **46803.31** (SINGLE) as-of 2026-12-11T22:47:45Z

## Data gaps

- `XAUUSD` **quote** — mt5:XAUUSDm:tick is 191630 min old — excluded from anchor
- `XAUUSD` **quote[2]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **daily bars[0]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **price_freshness** — spot metals/FX closed — closed Friday 21:00 UTC
- `XAUUSD` **proxy check** — https://api.binance.com/api/v3/ticker/price?symbol=XAUTUSDT -> HTTP 451
- `XAUUSD` **opening_range_15m** — no session open to anchor to (utc_day)
- `NAS100` **quote** — mt5:USTECm:tick is 191633 min old — excluded from anchor
- `NAS100` **price_freshness** — US equities closed — outside 13:30–20:00 UTC (now 22:47)
- `BTCUSD` **quote[0]** — https://api.binance.com/api/v3/ticker/price?symbol=BTCUSDT -> HTTP 451
- `BTCUSD` **quote** — mt5:BTCUSDm:tick is 189522 min old — excluded from anchor
- `BTCUSD` **daily bars[0]** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=1d&limit=200 -> HTTP 451
- `BTCUSD` **intraday bars** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=5m&limit=288 -> HTTP 451
- `BTCUSD` **session** — no daily bars — levels and indicators unavailable
- `BTCUSD` **vwap** — no intraday source — VWAP and OR unavailable

## Warnings

- XAUUSD: primary bar source failed, using fallback yahoo:GC=F:1d
