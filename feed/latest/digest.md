# Feed digest — 2026-12-10T08:50:07Z

**Desk grade: RE_ANCHOR** (schema v1, run `20261210T085007Z`)

> Feed is corroboration. The live broker print remains primary truth (playbook §2b).

## XAUUSD — RE_ANCHOR
- price: **None** (MISSING) as-of 2026-12-10T08:40:00Z
- session: O 3857.7 H 3867.1001 L 3777.1001 · gap +55.8999
- prior: H 3881.2 L 3740.0 C 3801.8
- ATR14: 110.6182 pts (2.918%) · RSI14: 48.2
- EMA: bearish stack (9<20<50)
- MACD: bullish (hist 32.0455)
- VWAP (UTC day): 3804.1854 — price below
- ⚠ FALLBACK: bars are GC=F futures ~156 bps above spot. ATR/RSI/MACD transfer across the basis; bar-derived LEVELS do not — do not read them as spot levels

## NAS100 — RE_ANCHOR
- price: **26852.4395** (STALE) as-of 2026-12-09T21:00:00Z
- session: O 26573.7109 H 26914.2598 L 26352.2695 · gap -117.6699
- prior: H 26785.7207 L 26456.1699 C 26691.3809
- ATR14: 705.191 pts (2.626%) · RSI14: 45.77
- EMA: bearish stack (9<20<50)
- MACD: bullish (hist 98.5504)
- VWAP (session): 26757.7216 — price below
- OR15: 26573.9961–26818.0547
- ⚠ US equities closed — outside 13:30–20:00 UTC (now 08:50)

## BTCUSD — MAP_ONLY
- price: **47720.29** (SINGLE) as-of 2026-12-10T08:50:08Z

## Data gaps

- `XAUUSD` **quote** — mt5:XAUUSDm:tick is 189352 min old — excluded from anchor
- `XAUUSD` **quote[1]** — https://api.gold-api.com/price/XAU -> HTTP 404
- `XAUUSD` **quote[2]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **daily bars[0]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **price** — anchor source unavailable and bars (yahoo:GC=F:5m) are a PROXY instrument, not this one — refusing to anchor on them
- `XAUUSD` **opening_range_15m** — no session open to anchor to (utc_day)
- `NAS100` **quote** — mt5:USTECm:tick is 189355 min old — excluded from anchor
- `NAS100` **quote** — cnbc:NDX:quote is 770 min old — excluded from anchor
- `NAS100` **price_freshness** — US equities closed — outside 13:30–20:00 UTC (now 08:50)
- `BTCUSD` **quote[0]** — https://api.binance.com/api/v3/ticker/price?symbol=BTCUSDT -> HTTP 451
- `BTCUSD` **quote** — mt5:BTCUSDm:tick is 187244 min old — excluded from anchor
- `BTCUSD` **daily bars[0]** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=1d&limit=200 -> HTTP 451
- `BTCUSD` **intraday bars** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=5m&limit=288 -> HTTP 451
- `BTCUSD` **session** — no daily bars — levels and indicators unavailable
- `BTCUSD` **vwap** — no intraday source — VWAP and OR unavailable

## Warnings

- XAUUSD: primary bar source failed, using fallback yahoo:GC=F:1d
- XAUUSD: anchor source unavailable and bars (yahoo:GC=F:5m) are a PROXY instrument, not this one — refusing to anchor on them
