# Feed digest — 2026-12-02T16:06:38Z

**Desk grade: MAP_ONLY** (schema v1, run `20261202T160638Z`)

> Feed is corroboration. The live broker print remains primary truth (playbook §2b).

## XAUUSD — MAP_ONLY
- price: **3647.8301** (SINGLE) as-of 2026-12-02T16:06:15Z
- session: O 3633.0 H 3705.5 L 3594.8 · gap +5.3
- prior: H 3704.2 L 3613.1001 C 3627.7
- basis: bars (`yahoo:GC=F:1d`) run +24.4699 (+67.1 bps) vs anchor
- ATR14: 111.7751 pts (3.044%) · RSI14: 40.4
- EMA: bearish stack (9<20<50)
- MACD: bearish (hist -1.5331)
- VWAP (UTC day): 3651.5727 — price above
- ⚠ FALLBACK: bars are GC=F futures ~156 bps above spot. ATR/RSI/MACD transfer across the basis; bar-derived LEVELS do not — do not read them as spot levels

## NAS100 — MAP_ONLY
- price: **27330.201** (SINGLE) as-of 2026-12-02T16:06:39Z
- session: O 27374.3066 H 27511.2344 L 27202.1211 · gap -149.4629
- prior: H 27570.9297 L 27103.3809 C 27523.7695
- basis: bars (`yahoo:^NDX:1d`) run -1.3748 (-0.5 bps) vs anchor
- ATR14: 776.861 pts (2.843%) · RSI14: 48.17
- EMA: bearish stack (9<20<50)
- MACD: bullish (hist 145.0031)
- VWAP (session): 27342.6243 — price below
- OR15: 27257.3203–27419.6309

## BTCUSD — MAP_ONLY
- price: **59564.85** (SINGLE) as-of 2026-12-02T16:06:40Z

## Data gaps

- `XAUUSD` **quote** — mt5:XAUUSDm:tick is 178269 min old — excluded from anchor
- `XAUUSD` **quote[2]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **daily bars[0]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **proxy check** — https://api.binance.com/api/v3/ticker/price?symbol=XAUTUSDT -> HTTP 451
- `XAUUSD` **opening_range_15m** — no session open to anchor to (utc_day)
- `NAS100` **quote** — mt5:USTECm:tick is 178272 min old — excluded from anchor
- `BTCUSD` **quote[0]** — https://api.binance.com/api/v3/ticker/price?symbol=BTCUSDT -> HTTP 451
- `BTCUSD` **quote** — mt5:BTCUSDm:tick is 176161 min old — excluded from anchor
- `BTCUSD` **daily bars[0]** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=1d&limit=200 -> HTTP 451
- `BTCUSD` **intraday bars** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=5m&limit=288 -> HTTP 451
- `BTCUSD` **session** — no daily bars — levels and indicators unavailable
- `BTCUSD` **vwap** — no intraday source — VWAP and OR unavailable

## Warnings

- XAUUSD: primary bar source failed, using fallback yahoo:GC=F:1d
