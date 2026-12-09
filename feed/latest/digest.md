# Feed digest — 2026-12-09T00:22:08Z

**Desk grade: RE_ANCHOR** (schema v1, run `20261209T002208Z`)

> Feed is corroboration. The live broker print remains primary truth (playbook §2b).

## XAUUSD — MAP_ONLY
- price: **3760.29** (SINGLE) as-of 2026-12-09T00:21:56Z
- session: O 3784.1001 H 3785.8999 L 3774.5 · gap -0.7
- prior: H 3847.8 L 3771.6001 C 3784.8
- basis: bars (`yahoo:GC=F:1d`) run +20.71 (+55.1 bps) vs anchor
- ATR14: 107.4035 pts (2.841%) · RSI14: 47.58
- EMA: bearish stack (9<20<50)
- MACD: bullish (hist 29.1138)
- VWAP (UTC day): 3777.8742 — price above
- ⚠ FALLBACK: bars are GC=F futures ~156 bps above spot. ATR/RSI/MACD transfer across the basis; bar-derived LEVELS do not — do not read them as spot levels

## NAS100 — RE_ANCHOR
- price: **26691.377** (STALE) as-of 2026-12-08T21:00:00Z
- session: O 26560.375 H 26785.7168 L 26456.166 · gap +106.1953
- prior: H 26635.7305 L 26342.6504 C 26454.1797
- ATR14: 716.2067 pts (2.683%) · RSI14: 44.38
- EMA: bearish stack (9<20<50)
- MACD: bullish (hist 98.2864)
- VWAP (session): 26606.2176 — price above
- OR15: 26523.9902–26696.8203
- ⚠ US equities closed — outside 13:30–20:00 UTC (now 00:22)

## BTCUSD — MAP_ONLY
- price: **47374.53** (SINGLE) as-of 2026-12-09T00:22:09Z

## Data gaps

- `XAUUSD` **quote** — mt5:XAUUSDm:tick is 187404 min old — excluded from anchor
- `XAUUSD` **quote[2]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **daily bars[0]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **proxy check** — https://api.binance.com/api/v3/ticker/price?symbol=XAUTUSDT -> HTTP 451
- `XAUUSD` **opening_range_15m** — no session open to anchor to (utc_day)
- `NAS100` **quote** — mt5:USTECm:tick is 187407 min old — excluded from anchor
- `NAS100` **quote** — cnbc:NDX:quote is 126 min old — excluded from anchor
- `NAS100` **price_freshness** — US equities closed — outside 13:30–20:00 UTC (now 00:22)
- `BTCUSD` **quote[0]** — https://api.binance.com/api/v3/ticker/price?symbol=BTCUSDT -> HTTP 451
- `BTCUSD` **quote** — mt5:BTCUSDm:tick is 185296 min old — excluded from anchor
- `BTCUSD` **daily bars[0]** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=1d&limit=200 -> HTTP 451
- `BTCUSD` **intraday bars** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=5m&limit=288 -> HTTP 451
- `BTCUSD` **session** — no daily bars — levels and indicators unavailable
- `BTCUSD` **vwap** — no intraday source — VWAP and OR unavailable

## Warnings

- XAUUSD: primary bar source failed, using fallback yahoo:GC=F:1d
