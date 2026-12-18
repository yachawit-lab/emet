# Feed digest — 2026-12-18T11:55:17Z

**Desk grade: RE_ANCHOR** (schema v1, run `20261218T115517Z`)

> Feed is corroboration. The live broker print remains primary truth (playbook §2b).

## XAUUSD — MAP_ONLY
- price: **3647.99** (SINGLE) as-of 2026-12-18T11:55:09Z
- session: O 3717.5 H 3731.8 L 3661.0 · gap -17.1001
- prior: H 3739.1001 L 3671.0 C 3734.6001
- basis: bars (`yahoo:GC=F:1d`) run +19.6101 (+53.8 bps) vs anchor
- ATR14: 106.9917 pts (2.917%) · RSI14: 42.84
- EMA: bearish stack (9<20<50)
- MACD: bullish (hist 10.0603)
- VWAP (UTC day): 3689.0473 — price below
- ⚠ FALLBACK: bars are GC=F futures ~156 bps above spot. ATR/RSI/MACD transfer across the basis; bar-derived LEVELS do not — do not read them as spot levels

## NAS100 — RE_ANCHOR
- price: **27406.2949** (STALE) as-of 2026-12-17T21:00:00Z
- session: O 26744.6094 H 27411.2793 L 26715.6602 · gap +491.9297
- prior: H 26359.2891 L 25786.4805 C 26252.6797
- ATR14: 732.5916 pts (2.673%) · RSI14: 53.19
- EMA: bearish stack (9<20<50)
- MACD: bullish (hist 89.9476)
- VWAP (session): 27151.5066 — price above
- OR15: 26715.6602–26903.4512
- ⚠ US equities closed — outside 13:30–20:00 UTC (now 11:55)

## BTCUSD — MAP_ONLY
- price: **44482.82** (SINGLE) as-of 2026-12-18T11:55:18Z

## Data gaps

- `XAUUSD` **quote** — mt5:XAUUSDm:tick is 201057 min old — excluded from anchor
- `XAUUSD` **quote[2]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **daily bars[0]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **proxy check** — https://api.binance.com/api/v3/ticker/price?symbol=XAUTUSDT -> HTTP 451
- `XAUUSD` **opening_range_15m** — no session open to anchor to (utc_day)
- `NAS100` **quote** — mt5:USTECm:tick is 201060 min old — excluded from anchor
- `NAS100` **quote** — cnbc:NDX:quote is 955 min old — excluded from anchor
- `NAS100` **price_freshness** — US equities closed — outside 13:30–20:00 UTC (now 11:55)
- `BTCUSD` **quote[0]** — https://api.binance.com/api/v3/ticker/price?symbol=BTCUSDT -> HTTP 451
- `BTCUSD` **quote** — mt5:BTCUSDm:tick is 198949 min old — excluded from anchor
- `BTCUSD` **daily bars[0]** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=1d&limit=200 -> HTTP 451
- `BTCUSD` **intraday bars** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=5m&limit=288 -> HTTP 451
- `BTCUSD` **session** — no daily bars — levels and indicators unavailable
- `BTCUSD` **vwap** — no intraday source — VWAP and OR unavailable

## Warnings

- XAUUSD: primary bar source failed, using fallback yahoo:GC=F:1d
