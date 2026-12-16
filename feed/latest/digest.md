# Feed digest — 2026-12-16T16:38:49Z

**Desk grade: MAP_ONLY** (schema v1, run `20261216T163849Z`)

> Feed is corroboration. The live broker print remains primary truth (playbook §2b).

## XAUUSD — MAP_ONLY
- price: **3618.6599** (SINGLE) as-of 2026-12-16T16:38:35Z
- session: O 3725.0 H 3727.2 L 3634.2 · gap -13.1001
- prior: H 3748.2 L 3673.3 C 3738.1001
- basis: bars (`yahoo:GC=F:1d`) run +18.0401 (+49.9 bps) vs anchor
- ATR14: 110.1671 pts (3.029%) · RSI14: 39.11
- EMA: bearish stack (9<20<50)
- MACD: bullish (hist 11.9813)
- VWAP (UTC day): 3674.7983 — price below
- ⚠ FALLBACK: bars are GC=F futures ~156 bps above spot. ATR/RSI/MACD transfer across the basis; bar-derived LEVELS do not — do not read them as spot levels

## NAS100 — MAP_ONLY
- price: **25854.165** (SINGLE) as-of 2026-12-16T16:38:50Z
- session: O 26119.0957 H 26130.5098 L 25786.4805 · gap +390.6152
- prior: H 26245.0195 L 25725.8594 C 25728.4805
- basis: bars (`yahoo:^NDX:1d`) run +0.9698 (+0.4 bps) vs anchor
- ATR14: 683.4815 pts (2.644%) · RSI14: 40.43
- EMA: bearish stack (9<20<50)
- MACD: bearish (hist -27.4403)
- VWAP (session): 25982.2523 — price below
- OR15: 26015.834–26125.5781

## BTCUSD — MAP_ONLY
- price: **42570.75** (SINGLE) as-of 2026-12-16T16:38:50Z

## Data gaps

- `XAUUSD` **quote** — mt5:XAUUSDm:tick is 198461 min old — excluded from anchor
- `XAUUSD` **quote[2]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **daily bars[0]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **proxy check** — https://api.binance.com/api/v3/ticker/price?symbol=XAUTUSDT -> HTTP 451
- `XAUUSD` **opening_range_15m** — no session open to anchor to (utc_day)
- `NAS100` **quote** — mt5:USTECm:tick is 198464 min old — excluded from anchor
- `BTCUSD` **quote[0]** — https://api.binance.com/api/v3/ticker/price?symbol=BTCUSDT -> HTTP 451
- `BTCUSD` **quote** — mt5:BTCUSDm:tick is 196353 min old — excluded from anchor
- `BTCUSD` **daily bars[0]** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=1d&limit=200 -> HTTP 451
- `BTCUSD` **intraday bars** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=5m&limit=288 -> HTTP 451
- `BTCUSD` **session** — no daily bars — levels and indicators unavailable
- `BTCUSD` **vwap** — no intraday source — VWAP and OR unavailable

## Warnings

- XAUUSD: primary bar source failed, using fallback yahoo:GC=F:1d
