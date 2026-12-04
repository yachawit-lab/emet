# Feed digest — 2026-12-04T14:15:09Z

**Desk grade: RE_ANCHOR** (schema v1, run `20261204T141509Z`)

> Feed is corroboration. The live broker print remains primary truth (playbook §2b).

## XAUUSD — MAP_ONLY
- price: **3729.3** (SINGLE) as-of 2026-12-04T14:14:44Z
- session: O 3759.1001 H 3778.7 L 3653.8 · gap -11.7998
- prior: H 3803.6001 L 3662.8999 C 3770.8999
- basis: bars (`yahoo:GC=F:1d`) run +9.0 (+24.1 bps) vs anchor
- ATR14: 114.6636 pts (3.067%) · RSI14: 45.17
- EMA: bearish stack (9<20<50)
- MACD: bullish (hist 17.5213)
- VWAP (UTC day): 3701.2939 — price above
- ⚠ FALLBACK: bars are GC=F futures ~156 bps above spot. ATR/RSI/MACD transfer across the basis; bar-derived LEVELS do not — do not read them as spot levels

## NAS100 — RE_ANCHOR
- price: **27610.9922** (STALE) as-of 2026-12-03T21:00:00Z
- session: O 27307.9805 H 27747.0801 L 27260.3398 · gap -59.5801
- prior: H 27511.2305 L 27202.1191 C 27367.5605
- ATR14: 756.1525 pts (2.739%) · RSI14: 50.26
- EMA: bearish stack (9<20<50)
- MACD: bullish (hist 186.3623)
- VWAP (session): 27557.4848 — price below
- OR15: 27260.3418–27439.2891

## BTCUSD — MAP_ONLY
- price: **51772.38** (SINGLE) as-of 2026-12-04T14:15:11Z

## Data gaps

- `XAUUSD` **quote** — mt5:XAUUSDm:tick is 181037 min old — excluded from anchor
- `XAUUSD` **quote[2]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **daily bars[0]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **proxy check** — https://api.binance.com/api/v3/ticker/price?symbol=XAUTUSDT -> HTTP 451
- `XAUUSD` **opening_range_15m** — no session open to anchor to (utc_day)
- `NAS100` **quote** — mt5:USTECm:tick is 181040 min old — excluded from anchor
- `NAS100` **quote** — cnbc:NDX:quote is 1095 min old — excluded from anchor
- `BTCUSD` **quote[0]** — https://api.binance.com/api/v3/ticker/price?symbol=BTCUSDT -> HTTP 451
- `BTCUSD` **quote** — mt5:BTCUSDm:tick is 178929 min old — excluded from anchor
- `BTCUSD` **daily bars[0]** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=1d&limit=200 -> HTTP 451
- `BTCUSD` **intraday bars** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=5m&limit=288 -> HTTP 451
- `BTCUSD` **session** — no daily bars — levels and indicators unavailable
- `BTCUSD` **vwap** — no intraday source — VWAP and OR unavailable

## Warnings

- XAUUSD: primary bar source failed, using fallback yahoo:GC=F:1d
