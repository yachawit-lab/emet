# Feed digest — 2026-12-17T01:25:07Z

**Desk grade: RE_ANCHOR** (schema v1, run `20261217T012507Z`)

> Feed is corroboration. The live broker print remains primary truth (playbook §2b).

## XAUUSD — MAP_ONLY
- price: **3662.0901** (SINGLE) as-of 2026-12-17T01:25:06Z
- session: O 3675.7 H 3695.8 L 3672.6001 · gap -62.4001
- prior: H 3748.2 L 3673.3 C 3738.1001
- basis: bars (`yahoo:GC=F:1d`) run +25.9099 (+70.8 bps) vs anchor
- ATR14: 107.4242 pts (2.913%) · RSI14: 42.14
- EMA: bearish stack (9<20<50)
- MACD: bullish (hist 15.2552)
- VWAP (UTC day): 3680.9911 — price above
- ⚠ FALLBACK: bars are GC=F futures ~156 bps above spot. ATR/RSI/MACD transfer across the basis; bar-derived LEVELS do not — do not read them as spot levels

## NAS100 — RE_ANCHOR
- price: **26252.6816** (STALE) as-of 2026-12-16T21:00:00Z
- session: O 26119.0957 H 26359.293 L 25786.4805 · gap +390.6152
- prior: H 26245.0195 L 25725.8594 C 25728.4805
- ATR14: 699.8244 pts (2.666%) · RSI14: 44.12
- EMA: bearish stack (9<20<50)
- MACD: bearish (hist -2.0645)
- VWAP (session): 26044.0264 — price above
- OR15: 26015.834–26125.5781
- ⚠ US equities closed — outside 13:30–20:00 UTC (now 01:25)

## BTCUSD — MAP_ONLY
- price: **44559.2** (SINGLE) as-of 2026-12-17T01:25:09Z

## Data gaps

- `XAUUSD` **quote** — mt5:XAUUSDm:tick is 198987 min old — excluded from anchor
- `XAUUSD` **quote[2]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **daily bars[0]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **proxy check** — https://api.binance.com/api/v3/ticker/price?symbol=XAUTUSDT -> HTTP 451
- `XAUUSD` **opening_range_15m** — no session open to anchor to (utc_day)
- `NAS100` **quote** — mt5:USTECm:tick is 198990 min old — excluded from anchor
- `NAS100` **quote** — cnbc:NDX:quote is 189 min old — excluded from anchor
- `NAS100` **price_freshness** — US equities closed — outside 13:30–20:00 UTC (now 01:25)
- `BTCUSD` **quote[0]** — https://api.binance.com/api/v3/ticker/price?symbol=BTCUSDT -> HTTP 451
- `BTCUSD` **quote** — mt5:BTCUSDm:tick is 196879 min old — excluded from anchor
- `BTCUSD` **daily bars[0]** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=1d&limit=200 -> HTTP 451
- `BTCUSD` **intraday bars** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=5m&limit=288 -> HTTP 451
- `BTCUSD` **session** — no daily bars — levels and indicators unavailable
- `BTCUSD` **vwap** — no intraday source — VWAP and OR unavailable

## Warnings

- XAUUSD: primary bar source failed, using fallback yahoo:GC=F:1d
