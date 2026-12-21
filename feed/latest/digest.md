# Feed digest — 2026-12-21T14:05:33Z

**Desk grade: RE_ANCHOR** (schema v1, run `20261221T140533Z`)

> Feed is corroboration. The live broker print remains primary truth (playbook §2b).

## XAUUSD — MAP_ONLY
- price: **3627.0601** (SINGLE) as-of 2026-12-21T14:05:04Z
- session: O 3677.8999 H 3708.0 L 3641.6001 · gap +0.0
- prior: H 3731.8 L 3644.2 C 3677.8999
- basis: bars (`yahoo:GC=F:1d`) run +18.7399 (+51.7 bps) vs anchor
- ATR14: 105.2068 pts (2.886%) · RSI14: 41.53
- EMA: bearish stack (9<20<50)
- MACD: bullish (hist 6.8585)
- VWAP (UTC day): 3669.5541 — price below
- ⚠ FALLBACK: bars are GC=F futures ~156 bps above spot. ATR/RSI/MACD transfer across the basis; bar-derived LEVELS do not — do not read them as spot levels

## NAS100 — RE_ANCHOR
- price: **27826.7617** (STALE) as-of 2026-12-18T21:00:00Z
- session: O 27336.3691 H 27838.7891 L 27245.5293 · gap -69.9199
- prior: H 27411.2793 L 26715.6602 C 27406.2891
- ATR14: 722.6427 pts (2.597%) · RSI14: 56.0
- EMA: bearish stack (9<20<50)
- MACD: bullish (hist 173.9848)
- VWAP (session): 27605.1511 — price above
- OR15: 27247.0137–27421.0352

## BTCUSD — MAP_ONLY
- price: **45220.74** (SINGLE) as-of 2026-12-21T14:05:34Z

## Data gaps

- `XAUUSD` **quote** — mt5:XAUUSDm:tick is 205508 min old — excluded from anchor
- `XAUUSD` **quote[2]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **daily bars[0]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **proxy check** — https://api.binance.com/api/v3/ticker/price?symbol=XAUTUSDT -> HTTP 451
- `XAUUSD` **opening_range_15m** — no session open to anchor to (utc_day)
- `NAS100` **quote** — mt5:USTECm:tick is 205511 min old — excluded from anchor
- `NAS100` **quote** — cnbc:NDX:quote is 3966 min old — excluded from anchor
- `BTCUSD` **quote[0]** — https://api.binance.com/api/v3/ticker/price?symbol=BTCUSDT -> HTTP 451
- `BTCUSD` **quote** — mt5:BTCUSDm:tick is 203400 min old — excluded from anchor
- `BTCUSD` **daily bars[0]** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=1d&limit=200 -> HTTP 451
- `BTCUSD` **intraday bars** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=5m&limit=288 -> HTTP 451
- `BTCUSD` **session** — no daily bars — levels and indicators unavailable
- `BTCUSD` **vwap** — no intraday source — VWAP and OR unavailable

## Warnings

- XAUUSD: primary bar source failed, using fallback yahoo:GC=F:1d
