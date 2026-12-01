# Feed digest — 2026-12-01T00:16:39Z

**Desk grade: RE_ANCHOR** (schema v1, run `20261201T001639Z`)

> Feed is corroboration. The live broker print remains primary truth (playbook §2b).

## XAUUSD — MAP_ONLY
- price: **3637.47** (SINGLE) as-of 2026-12-01T00:16:31Z
- session: O 3653.0 H 3661.3999 L 3639.3 · gap +13.3999
- prior: H 3683.5 L 3549.8999 C 3639.6001
- basis: bars (`yahoo:GC=F:1d`) run +2.83 (+7.8 bps) vs anchor
- ATR14: 108.1251 pts (2.97%) · RSI14: 37.03
- EMA: bearish stack (9<20<50)
- MACD: bearish (hist -17.2106)
- VWAP (UTC day): 3643.8475 — price below
- ⚠ FALLBACK: bars are GC=F futures ~156 bps above spot. ATR/RSI/MACD transfer across the basis; bar-derived LEVELS do not — do not read them as spot levels

## NAS100 — RE_ANCHOR
- price: **27065.4316** (STALE) as-of 2026-11-30T21:00:00Z
- session: O 26890.6914 H 27191.7402 L 26853.8574 · gap +164.3008
- prior: H 26757.1992 L 26166.8691 C 26726.3906
- ATR14: 835.436 pts (3.087%) · RSI14: 46.24
- EMA: bearish stack (9<20<50)
- MACD: bullish (hist 29.1607)
- VWAP (session): 27015.1516 — price above
- OR15: 26916.8086–27044.9375
- ⚠ US equities closed — outside 13:30–20:00 UTC (now 00:16)

## BTCUSD — MAP_ONLY
- price: **59474.08** (SINGLE) as-of 2026-12-01T00:16:41Z

## Data gaps

- `XAUUSD` **quote** — mt5:XAUUSDm:tick is 175879 min old — excluded from anchor
- `XAUUSD` **quote[2]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **daily bars[0]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **proxy check** — https://api.binance.com/api/v3/ticker/price?symbol=XAUTUSDT -> HTTP 451
- `XAUUSD` **opening_range_15m** — no session open to anchor to (utc_day)
- `NAS100` **quote** — mt5:USTECm:tick is 175882 min old — excluded from anchor
- `NAS100` **quote** — cnbc:NDX:quote is 121 min old — excluded from anchor
- `NAS100` **price_freshness** — US equities closed — outside 13:30–20:00 UTC (now 00:16)
- `BTCUSD` **quote[0]** — https://api.binance.com/api/v3/ticker/price?symbol=BTCUSDT -> HTTP 451
- `BTCUSD` **quote** — mt5:BTCUSDm:tick is 173771 min old — excluded from anchor
- `BTCUSD` **daily bars[0]** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=1d&limit=200 -> HTTP 451
- `BTCUSD` **intraday bars** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=5m&limit=288 -> HTTP 451
- `BTCUSD` **session** — no daily bars — levels and indicators unavailable
- `BTCUSD` **vwap** — no intraday source — VWAP and OR unavailable

## Warnings

- XAUUSD: primary bar source failed, using fallback yahoo:GC=F:1d
