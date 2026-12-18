# Feed digest — 2026-12-18T18:26:11Z

**Desk grade: MAP_ONLY** (schema v1, run `20261218T182611Z`)

> Feed is corroboration. The live broker print remains primary truth (playbook §2b).

## XAUUSD — MAP_ONLY
- price: **3658.8101** (SINGLE) as-of 2026-12-18T18:26:10Z
- session: O 3717.5 H 3731.8 L 3644.2 · gap -17.1001
- prior: H 3739.1001 L 3671.0 C 3734.6001
- basis: bars (`yahoo:GC=F:1d`) run +16.5898 (+45.3 bps) vs anchor
- ATR14: 108.1917 pts (2.944%) · RSI14: 43.28
- EMA: bearish stack (9<20<50)
- MACD: bullish (hist 10.558)
- VWAP (UTC day): 3673.5301 — price above
- ⚠ FALLBACK: bars are GC=F futures ~156 bps above spot. ATR/RSI/MACD transfer across the basis; bar-derived LEVELS do not — do not read them as spot levels

## NAS100 — MAP_ONLY
- price: **27750.112** (SINGLE) as-of 2026-12-18T18:26:12Z
- session: O 27336.3691 H 27803.7246 L 27245.5273 · gap -69.9199
- prior: H 27411.2793 L 26715.6602 C 27406.2891
- basis: bars (`yahoo:^NDX:1d`) run +0.5696 (+0.2 bps) vs anchor
- ATR14: 720.1349 pts (2.595%) · RSI14: 55.52
- EMA: bearish stack (9<20<50)
- MACD: bullish (hist 169.1271)
- VWAP (session): 27553.3868 — price above
- OR15: 27247.0137–27421.0352

## BTCUSD — MAP_ONLY
- price: **45891.58** (SINGLE) as-of 2026-12-18T18:26:12Z

## Data gaps

- `XAUUSD` **quote** — mt5:XAUUSDm:tick is 201448 min old — excluded from anchor
- `XAUUSD` **quote[2]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **daily bars[0]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **proxy check** — https://api.binance.com/api/v3/ticker/price?symbol=XAUTUSDT -> HTTP 451
- `XAUUSD` **opening_range_15m** — no session open to anchor to (utc_day)
- `NAS100` **quote** — mt5:USTECm:tick is 201451 min old — excluded from anchor
- `BTCUSD` **quote[0]** — https://api.binance.com/api/v3/ticker/price?symbol=BTCUSDT -> HTTP 451
- `BTCUSD` **quote** — mt5:BTCUSDm:tick is 199340 min old — excluded from anchor
- `BTCUSD` **daily bars[0]** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=1d&limit=200 -> HTTP 451
- `BTCUSD` **intraday bars** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=5m&limit=288 -> HTTP 451
- `BTCUSD` **session** — no daily bars — levels and indicators unavailable
- `BTCUSD` **vwap** — no intraday source — VWAP and OR unavailable

## Warnings

- XAUUSD: primary bar source failed, using fallback yahoo:GC=F:1d
