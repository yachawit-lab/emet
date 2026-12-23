# Feed digest — 2026-12-23T18:05:40Z

**Desk grade: MAP_ONLY** (schema v1, run `20261223T180540Z`)

> Feed is corroboration. The live broker print remains primary truth (playbook §2b).

## XAUUSD — MAP_ONLY
- price: **3605.3201** (SINGLE) as-of 2026-12-23T18:05:38Z
- session: O 3616.1001 H 3628.6001 L 3581.6001 · gap +8.8
- prior: H 3646.3999 L 3583.8999 C 3607.3
- basis: bars (`yahoo:GC=F:1d`) run +18.4799 (+51.3 bps) vs anchor
- ATR14: 99.0049 pts (2.732%) · RSI14: 40.81
- EMA: bearish stack (9<20<50)
- MACD: bullish (hist 0.4832)
- VWAP (UTC day): 3607.9056 — price above
- ⚠ FALLBACK: bars are GC=F futures ~156 bps above spot. ATR/RSI/MACD transfer across the basis; bar-derived LEVELS do not — do not read them as spot levels

## NAS100 — MAP_ONLY
- price: **27727.901** (SINGLE) as-of 2026-12-23T18:05:41Z
- session: O 27488.5918 H 27740.8496 L 27413.8242 · gap -409.3281
- prior: H 28038.5996 L 27682.3105 C 27897.9199
- basis: bars (`yahoo:^NDX:1d`) run -0.1881 (-0.1 bps) vs anchor
- ATR14: 681.2978 pts (2.457%) · RSI14: 54.95
- EMA: mixed / no clean stack
- MACD: bullish (hist 239.1256)
- VWAP (session): 27635.4965 — price above
- OR15: 27421.3164–27677.0312

## BTCUSD — MAP_ONLY
- price: **46825.25** (SINGLE) as-of 2026-12-23T18:05:42Z

## Data gaps

- `XAUUSD` **quote** — mt5:XAUUSDm:tick is 208628 min old — excluded from anchor
- `XAUUSD` **quote[2]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **daily bars[0]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **proxy check** — https://api.binance.com/api/v3/ticker/price?symbol=XAUTUSDT -> HTTP 451
- `XAUUSD` **opening_range_15m** — no session open to anchor to (utc_day)
- `NAS100` **quote** — mt5:USTECm:tick is 208631 min old — excluded from anchor
- `BTCUSD` **quote[0]** — https://api.binance.com/api/v3/ticker/price?symbol=BTCUSDT -> HTTP 451
- `BTCUSD` **quote** — mt5:BTCUSDm:tick is 206520 min old — excluded from anchor
- `BTCUSD` **daily bars[0]** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=1d&limit=200 -> HTTP 451
- `BTCUSD` **intraday bars** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=5m&limit=288 -> HTTP 451
- `BTCUSD` **session** — no daily bars — levels and indicators unavailable
- `BTCUSD` **vwap** — no intraday source — VWAP and OR unavailable

## Warnings

- XAUUSD: primary bar source failed, using fallback yahoo:GC=F:1d
