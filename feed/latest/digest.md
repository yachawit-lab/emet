# Feed digest — 2026-12-03T20:32:32Z

**Desk grade: RE_ANCHOR** (schema v1, run `20261203T203232Z`)

> Feed is corroboration. The live broker print remains primary truth (playbook §2b).

## XAUUSD — MAP_ONLY
- price: **3750.3201** (SINGLE) as-of 2026-12-03T20:32:13Z
- session: O 3687.1001 H 3803.3999 L 3662.8999 · gap +7.6001
- prior: H 3706.0 L 3594.8 C 3679.5
- basis: bars (`yahoo:GC=F:1d`) run +26.9799 (+71.9 bps) vs anchor
- ATR14: 113.8611 pts (3.014%) · RSI14: 47.33
- EMA: bearish stack (9<20<50)
- MACD: bullish (hist 11.7397)
- VWAP (UTC day): 3749.2075 — price above
- ⚠ FALLBACK: bars are GC=F futures ~156 bps above spot. ATR/RSI/MACD transfer across the basis; bar-derived LEVELS do not — do not read them as spot levels

## NAS100 — RE_ANCHOR
- price: **27620.036** (STALE) as-of 2026-12-03T20:32:33Z
- session: O 27307.9805 H 27747.082 L 27260.3418 · gap -59.5801
- prior: H 27511.2305 L 27202.1191 C 27367.5605
- basis: bars (`yahoo:^NDX:1d`) run -1.5497 (-0.6 bps) vs anchor
- ATR14: 756.1463 pts (2.738%) · RSI14: 50.31
- EMA: bearish stack (9<20<50)
- MACD: bullish (hist 186.845)
- VWAP (session): 27547.6776 — price below
- OR15: 27260.3418–27439.2891
- ⚠ US equities closed — outside 13:30–20:00 UTC (now 20:32)

## BTCUSD — MAP_ONLY
- price: **52390.54** (SINGLE) as-of 2026-12-03T20:32:34Z

## Data gaps

- `XAUUSD` **quote** — mt5:XAUUSDm:tick is 179975 min old — excluded from anchor
- `XAUUSD` **quote[2]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **daily bars[0]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **proxy check** — https://api.binance.com/api/v3/ticker/price?symbol=XAUTUSDT -> HTTP 451
- `XAUUSD` **opening_range_15m** — no session open to anchor to (utc_day)
- `NAS100` **quote** — mt5:USTECm:tick is 179978 min old — excluded from anchor
- `NAS100` **price_freshness** — US equities closed — outside 13:30–20:00 UTC (now 20:32)
- `BTCUSD` **quote[0]** — https://api.binance.com/api/v3/ticker/price?symbol=BTCUSDT -> HTTP 451
- `BTCUSD` **quote** — mt5:BTCUSDm:tick is 177867 min old — excluded from anchor
- `BTCUSD` **daily bars[0]** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=1d&limit=200 -> HTTP 451
- `BTCUSD` **intraday bars** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=5m&limit=288 -> HTTP 451
- `BTCUSD` **session** — no daily bars — levels and indicators unavailable
- `BTCUSD` **vwap** — no intraday source — VWAP and OR unavailable

## Warnings

- XAUUSD: primary bar source failed, using fallback yahoo:GC=F:1d
