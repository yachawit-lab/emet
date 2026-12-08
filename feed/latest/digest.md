# Feed digest — 2026-12-08T17:35:15Z

**Desk grade: MAP_ONLY** (schema v1, run `20261208T173515Z`)

> Feed is corroboration. The live broker print remains primary truth (playbook §2b).

## XAUUSD — MAP_ONLY
- price: **3775.96** (SINGLE) as-of 2026-12-08T17:34:55Z
- session: O 3825.6001 H 3826.3 L 3781.5 · gap +40.8
- prior: H 3847.8 L 3771.6001 C 3784.8
- basis: bars (`yahoo:GC=F:1d`) run +25.4399 (+67.4 bps) vs anchor
- ATR14: 109.7892 pts (2.888%) · RSI14: 49.0
- EMA: bearish stack (9<20<50)
- MACD: bullish (hist 30.4157)
- VWAP (UTC day): 3803.4554 — price below
- ⚠ FALLBACK: bars are GC=F futures ~156 bps above spot. ATR/RSI/MACD transfer across the basis; bar-derived LEVELS do not — do not read them as spot levels

## NAS100 — MAP_ONLY
- price: **26602.733** (SINGLE) as-of 2026-12-08T17:35:16Z
- session: O 26560.375 H 26785.7168 L 26456.166 · gap +106.1953
- prior: H 26635.7305 L 26342.6504 C 26454.1797
- basis: bars (`yahoo:^NDX:1d`) run -0.0006 (-0.0 bps) vs anchor
- ATR14: 716.2211 pts (2.692%) · RSI14: 43.64
- EMA: bearish stack (9<20<50)
- MACD: bullish (hist 92.624)
- VWAP (session): 26579.8522 — price above
- OR15: 26523.9902–26696.8203

## BTCUSD — MAP_ONLY
- price: **46858.26** (SINGLE) as-of 2026-12-08T17:35:17Z

## Data gaps

- `XAUUSD` **quote** — mt5:XAUUSDm:tick is 186997 min old — excluded from anchor
- `XAUUSD` **quote[2]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **daily bars[0]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **proxy check** — https://api.binance.com/api/v3/ticker/price?symbol=XAUTUSDT -> HTTP 451
- `XAUUSD` **opening_range_15m** — no session open to anchor to (utc_day)
- `NAS100` **quote** — mt5:USTECm:tick is 187000 min old — excluded from anchor
- `BTCUSD` **quote[0]** — https://api.binance.com/api/v3/ticker/price?symbol=BTCUSDT -> HTTP 451
- `BTCUSD` **quote** — mt5:BTCUSDm:tick is 184889 min old — excluded from anchor
- `BTCUSD` **daily bars[0]** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=1d&limit=200 -> HTTP 451
- `BTCUSD` **intraday bars** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=5m&limit=288 -> HTTP 451
- `BTCUSD` **session** — no daily bars — levels and indicators unavailable
- `BTCUSD` **vwap** — no intraday source — VWAP and OR unavailable

## Warnings

- XAUUSD: primary bar source failed, using fallback yahoo:GC=F:1d
