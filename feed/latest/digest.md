# Feed digest — 2026-12-17T23:38:16Z

**Desk grade: RE_ANCHOR** (schema v1, run `20261217T233816Z`)

> Feed is corroboration. The live broker print remains primary truth (playbook §2b).

## XAUUSD — MAP_ONLY
- price: **3691.3** (SINGLE) as-of 2026-12-17T23:38:08Z
- session: O 3675.7 H 3718.0 L 3708.0 · gap +36.8999
- prior: H 3727.2 L 3632.7 C 3638.8
- basis: bars (`yahoo:GC=F:1d`) run +17.0 (+46.1 bps) vs anchor
- ATR14: 108.0539 pts (2.914%) · RSI14: 45.01
- EMA: bearish stack (9<20<50)
- MACD: bullish (hist 11.8931)
- VWAP (UTC day): 3703.5301 — price above
- ⚠ FALLBACK: bars are GC=F futures ~156 bps above spot. ATR/RSI/MACD transfer across the basis; bar-derived LEVELS do not — do not read them as spot levels

## NAS100 — RE_ANCHOR
- price: **27406.2949** (STALE) as-of 2026-12-17T21:00:00Z
- session: O 26744.6094 H 27411.2754 L 26715.6602 · gap +491.9297
- prior: H 26359.2891 L 25786.4805 C 26252.6797
- ATR14: 732.5913 pts (2.673%) · RSI14: 53.19
- EMA: bearish stack (9<20<50)
- MACD: bullish (hist 89.948)
- VWAP (session): 27133.4186 — price above
- OR15: 26715.6602–26903.4512
- ⚠ US equities closed — outside 13:30–20:00 UTC (now 23:38)

## BTCUSD — MAP_ONLY
- price: **44799.36** (SINGLE) as-of 2026-12-17T23:38:18Z

## Data gaps

- `XAUUSD` **quote** — mt5:XAUUSDm:tick is 200320 min old — excluded from anchor
- `XAUUSD` **quote[2]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **daily bars[0]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **proxy check** — https://api.binance.com/api/v3/ticker/price?symbol=XAUTUSDT -> HTTP 451
- `XAUUSD` **opening_range_15m** — no session open to anchor to (utc_day)
- `NAS100` **quote** — mt5:USTECm:tick is 200323 min old — excluded from anchor
- `NAS100` **quote** — cnbc:NDX:quote is 82 min old — excluded from anchor
- `NAS100` **price_freshness** — US equities closed — outside 13:30–20:00 UTC (now 23:38)
- `BTCUSD` **quote[0]** — https://api.binance.com/api/v3/ticker/price?symbol=BTCUSDT -> HTTP 451
- `BTCUSD` **quote** — mt5:BTCUSDm:tick is 198212 min old — excluded from anchor
- `BTCUSD` **daily bars[0]** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=1d&limit=200 -> HTTP 451
- `BTCUSD` **intraday bars** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=5m&limit=288 -> HTTP 451
- `BTCUSD` **session** — no daily bars — levels and indicators unavailable
- `BTCUSD` **vwap** — no intraday source — VWAP and OR unavailable

## Warnings

- XAUUSD: primary bar source failed, using fallback yahoo:GC=F:1d
