# Feed digest — 2026-12-03T15:43:22Z

**Desk grade: MAP_ONLY** (schema v1, run `20261203T154322Z`)

> Feed is corroboration. The live broker print remains primary truth (playbook §2b).

## XAUUSD — MAP_ONLY
- price: **3757.03** (SINGLE) as-of 2026-12-03T15:43:13Z
- session: O 3687.1001 H 3803.3999 L 3662.8999 · gap +7.6001
- prior: H 3706.0 L 3594.8 C 3679.5
- basis: bars (`yahoo:GC=F:1d`) run +31.47 (+83.8 bps) vs anchor
- ATR14: 113.8611 pts (3.005%) · RSI14: 47.98
- EMA: bearish stack (9<20<50)
- MACD: bullish (hist 12.4545)
- VWAP (UTC day): 3743.4693 — price above
- ⚠ FALLBACK: bars are GC=F futures ~156 bps above spot. ATR/RSI/MACD transfer across the basis; bar-derived LEVELS do not — do not read them as spot levels

## NAS100 — MAP_ONLY
- price: **27502.449** (SINGLE) as-of 2026-12-03T15:43:23Z
- session: O 27307.9805 H 27544.2871 L 27260.3418 · gap -59.5801
- prior: H 27511.2305 L 27202.1191 C 27367.5605
- basis: bars (`yahoo:^NDX:1d`) run -3.7928 (-1.4 bps) vs anchor
- ATR14: 741.6609 pts (2.697%) · RSI14: 49.43
- EMA: bearish stack (9<20<50)
- MACD: bullish (hist 179.1977)
- VWAP (session): 27413.7881 — price above
- OR15: 27260.3418–27439.2891

## BTCUSD — MAP_ONLY
- price: **54221.15** (SINGLE) as-of 2026-12-03T15:43:23Z

## Data gaps

- `XAUUSD` **quote** — mt5:XAUUSDm:tick is 179685 min old — excluded from anchor
- `XAUUSD` **quote[2]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **daily bars[0]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **proxy check** — https://api.binance.com/api/v3/ticker/price?symbol=XAUTUSDT -> HTTP 451
- `XAUUSD` **opening_range_15m** — no session open to anchor to (utc_day)
- `NAS100` **quote** — mt5:USTECm:tick is 179688 min old — excluded from anchor
- `BTCUSD` **quote[0]** — https://api.binance.com/api/v3/ticker/price?symbol=BTCUSDT -> HTTP 451
- `BTCUSD` **quote** — mt5:BTCUSDm:tick is 177577 min old — excluded from anchor
- `BTCUSD` **daily bars[0]** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=1d&limit=200 -> HTTP 451
- `BTCUSD` **intraday bars** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=5m&limit=288 -> HTTP 451
- `BTCUSD` **session** — no daily bars — levels and indicators unavailable
- `BTCUSD` **vwap** — no intraday source — VWAP and OR unavailable

## Warnings

- XAUUSD: primary bar source failed, using fallback yahoo:GC=F:1d
