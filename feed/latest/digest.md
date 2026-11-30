# Feed digest — 2026-11-30T18:13:20Z

**Desk grade: MAP_ONLY** (schema v1, run `20261130T181320Z`)

> Feed is corroboration. The live broker print remains primary truth (playbook §2b).

## XAUUSD — MAP_ONLY
- price: **3662.3701** (SINGLE) as-of 2026-11-30T18:13:00Z
- session: O 3684.1001 H 3731.3 L 3634.6001 · gap +44.5
- prior: H 3683.5 L 3549.8999 C 3639.6001
- basis: bars (`yahoo:GC=F:1d`) run +1.9299 (+5.3 bps) vs anchor
- ATR14: 113.4537 pts (3.096%) · RSI14: 38.71
- EMA: bearish stack (9<20<50)
- MACD: bearish (hist -15.6789)
- VWAP (UTC day): 3676.6095 — price below
- ⚠ FALLBACK: bars are GC=F futures ~156 bps above spot. ATR/RSI/MACD transfer across the basis; bar-derived LEVELS do not — do not read them as spot levels

## NAS100 — MAP_ONLY
- price: **27112.933** (SINGLE) as-of 2026-11-30T18:13:21Z
- session: O 26890.6914 H 27174.7539 L 26853.8574 · gap +164.3008
- prior: H 26757.1992 L 26166.8691 C 26726.3906
- basis: bars (`yahoo:^NDX:1d`) run +0.3619 (+0.1 bps) vs anchor
- ATR14: 834.2227 pts (3.077%) · RSI14: 46.57
- EMA: bearish stack (9<20<50)
- MACD: bullish (hist 32.2152)
- VWAP (session): 26992.5898 — price above
- OR15: 26916.8086–27044.9375

## BTCUSD — MAP_ONLY
- price: **58514.33** (SINGLE) as-of 2026-11-30T18:13:21Z

## Data gaps

- `XAUUSD` **quote** — mt5:XAUUSDm:tick is 175515 min old — excluded from anchor
- `XAUUSD` **quote[2]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **daily bars[0]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **proxy check** — https://api.binance.com/api/v3/ticker/price?symbol=XAUTUSDT -> HTTP 451
- `XAUUSD` **opening_range_15m** — no session open to anchor to (utc_day)
- `NAS100` **quote** — mt5:USTECm:tick is 175518 min old — excluded from anchor
- `BTCUSD` **quote[0]** — https://api.binance.com/api/v3/ticker/price?symbol=BTCUSDT -> HTTP 451
- `BTCUSD` **quote** — mt5:BTCUSDm:tick is 173407 min old — excluded from anchor
- `BTCUSD` **daily bars[0]** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=1d&limit=200 -> HTTP 451
- `BTCUSD` **intraday bars** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=5m&limit=288 -> HTTP 451
- `BTCUSD` **session** — no daily bars — levels and indicators unavailable
- `BTCUSD` **vwap** — no intraday source — VWAP and OR unavailable

## Warnings

- XAUUSD: primary bar source failed, using fallback yahoo:GC=F:1d
