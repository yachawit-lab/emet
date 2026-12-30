# Feed digest — 2026-12-30T18:39:43Z

**Desk grade: MAP_ONLY** (schema v1, run `20261230T183943Z`)

> Feed is corroboration. The live broker print remains primary truth (playbook §2b).

## XAUUSD — MAP_ONLY
- price: **3521.21** (SINGLE) as-of 2026-12-30T18:39:26Z
- session: O 0.0 H 0.0 L 0.0 · gap -3564.2
- prior: H 3637.7 L 3550.2 C 3564.2
- basis: bars (`yahoo:GC=F:1d`) run +7.3901 (+21.0 bps) vs anchor
- ATR14: 342.1441 pts (9.696%) · RSI14: 35.55
- EMA: bearish stack (9<20<50)
- MACD: bearish (hist -6.4473)
- ⚠ FALLBACK: bars are GC=F futures ~156 bps above spot. ATR/RSI/MACD transfer across the basis; bar-derived LEVELS do not — do not read them as spot levels

## NAS100 — MAP_ONLY
- price: **27527.64** (SINGLE) as-of 2026-12-30T18:39:44Z
- session: O 27832.7285 H 27887.6387 L 27480.2148 · gap +76.959
- prior: H 27943.5 L 27697.7598 C 27755.7695
- basis: bars (`yahoo:^NDX:1d`) run -0.2845 (-0.1 bps) vs anchor
- ATR14: 582.7351 pts (2.117%) · RSI14: 51.88
- EMA: mixed / no clean stack
- MACD: bullish (hist 161.1938)
- VWAP (session): 27687.7945 — price below
- OR15: 27774.2949–27864.3047

## BTCUSD — MAP_ONLY
- price: **48401.72** (SINGLE) as-of 2026-12-30T18:39:44Z

## Data gaps

- `XAUUSD` **quote** — mt5:XAUUSDm:tick is 218742 min old — excluded from anchor
- `XAUUSD` **quote[2]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **daily bars[0]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **intraday bars** — yahoo: unexpected payload for GC=F: 'timestamp'
- `XAUUSD` **proxy check** — https://api.binance.com/api/v3/ticker/price?symbol=XAUTUSDT -> HTTP 451
- `XAUUSD` **vwap** — no intraday source — VWAP and OR unavailable
- `NAS100` **quote** — mt5:USTECm:tick is 218745 min old — excluded from anchor
- `BTCUSD` **quote[0]** — https://api.binance.com/api/v3/ticker/price?symbol=BTCUSDT -> HTTP 451
- `BTCUSD` **quote** — mt5:BTCUSDm:tick is 216634 min old — excluded from anchor
- `BTCUSD` **daily bars[0]** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=1d&limit=200 -> HTTP 451
- `BTCUSD` **intraday bars** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=5m&limit=288 -> HTTP 451
- `BTCUSD` **session** — no daily bars — levels and indicators unavailable
- `BTCUSD` **vwap** — no intraday source — VWAP and OR unavailable

## Warnings

- XAUUSD: primary bar source failed, using fallback yahoo:GC=F:1d
