# Feed digest — 2026-12-04T19:51:08Z

**Desk grade: MAP_ONLY** (schema v1, run `20261204T195108Z`)

> Feed is corroboration. The live broker print remains primary truth (playbook §2b).

## XAUUSD — MAP_ONLY
- price: **3782.0801** (SINGLE) as-of 2026-12-04T19:50:45Z
- session: O 3759.1001 H 3814.0 L 3653.6001 · gap -11.7998
- prior: H 3803.6001 L 3662.8999 C 3770.8999
- basis: bars (`yahoo:GC=F:1d`) run +24.1199 (+63.8 bps) vs anchor
- ATR14: 117.1993 pts (3.079%) · RSI14: 49.12
- EMA: bearish stack (9<20<50)
- MACD: bullish (hist 21.8545)
- VWAP (UTC day): 3727.03 — price above
- ⚠ FALLBACK: bars are GC=F futures ~156 bps above spot. ATR/RSI/MACD transfer across the basis; bar-derived LEVELS do not — do not read them as spot levels

## NAS100 — MAP_ONLY
- price: **26952.687** (SINGLE) as-of 2026-12-04T19:51:08Z
- session: O 27119.582 H 27274.0918 L 26853.252 · gap -491.4082
- prior: H 27747.0801 L 27260.3398 C 27610.9902
- basis: bars (`yahoo:^NDX:1d`) run +3.8091 (+1.4 bps) vs anchor
- ATR14: 756.2658 pts (2.806%) · RSI14: 45.58
- EMA: bearish stack (9<20<50)
- MACD: bullish (hist 164.8488)
- VWAP (session): 27004.7088 — price below
- OR15: 27119.3789–27267.0938

## BTCUSD — MAP_ONLY
- price: **48705.96** (SINGLE) as-of 2026-12-04T19:51:09Z

## Data gaps

- `XAUUSD` **quote** — mt5:XAUUSDm:tick is 181373 min old — excluded from anchor
- `XAUUSD` **quote[2]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **daily bars[0]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **proxy check** — https://api.binance.com/api/v3/ticker/price?symbol=XAUTUSDT -> HTTP 451
- `XAUUSD` **opening_range_15m** — no session open to anchor to (utc_day)
- `NAS100` **quote** — mt5:USTECm:tick is 181376 min old — excluded from anchor
- `BTCUSD` **quote[0]** — https://api.binance.com/api/v3/ticker/price?symbol=BTCUSDT -> HTTP 451
- `BTCUSD` **quote** — mt5:BTCUSDm:tick is 179265 min old — excluded from anchor
- `BTCUSD` **daily bars[0]** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=1d&limit=200 -> HTTP 451
- `BTCUSD` **intraday bars** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=5m&limit=288 -> HTTP 451
- `BTCUSD` **session** — no daily bars — levels and indicators unavailable
- `BTCUSD` **vwap** — no intraday source — VWAP and OR unavailable

## Warnings

- XAUUSD: primary bar source failed, using fallback yahoo:GC=F:1d
