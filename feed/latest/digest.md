# Feed digest — 2026-12-09T19:53:29Z

**Desk grade: MAP_ONLY** (schema v1, run `20261209T195329Z`)

> Feed is corroboration. The live broker print remains primary truth (playbook §2b).

## XAUUSD — MAP_ONLY
- price: **3769.8999** (SINGLE) as-of 2026-12-09T19:53:06Z
- session: O 3784.1001 H 3841.7 L 3741.2 · gap -13.0
- prior: H 3826.3 L 3778.8999 C 3797.1001
- basis: bars (`yahoo:GC=F:1d`) run +14.6001 (+38.7 bps) vs anchor
- ATR14: 109.2982 pts (2.888%) · RSI14: 47.82
- EMA: bearish stack (9<20<50)
- MACD: bullish (hist 31.1786)
- VWAP (UTC day): 3792.8838 — price below
- ⚠ FALLBACK: bars are GC=F futures ~156 bps above spot. ATR/RSI/MACD transfer across the basis; bar-derived LEVELS do not — do not read them as spot levels

## NAS100 — MAP_ONLY
- price: **26657.047** (SINGLE) as-of 2026-12-09T19:53:29Z
- session: O 26573.7129 H 26914.2637 L 26501.7559 · gap -117.668
- prior: H 26785.7207 L 26456.1699 C 26691.3809
- basis: bars (`yahoo:^NDX:1d`) run +0.996 (+0.4 bps) vs anchor
- ATR14: 694.5142 pts (2.605%) · RSI14: 44.15
- EMA: bearish stack (9<20<50)
- MACD: bullish (hist 86.1338)
- VWAP (session): 26756.5389 — price below
- OR15: 26573.9961–26818.0547

## BTCUSD — MAP_ONLY
- price: **49767.61** (SINGLE) as-of 2026-12-09T19:53:30Z

## Data gaps

- `XAUUSD` **quote** — mt5:XAUUSDm:tick is 188576 min old — excluded from anchor
- `XAUUSD` **quote[2]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **daily bars[0]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **proxy check** — https://api.binance.com/api/v3/ticker/price?symbol=XAUTUSDT -> HTTP 451
- `XAUUSD` **opening_range_15m** — no session open to anchor to (utc_day)
- `NAS100` **quote** — mt5:USTECm:tick is 188579 min old — excluded from anchor
- `BTCUSD` **quote[0]** — https://api.binance.com/api/v3/ticker/price?symbol=BTCUSDT -> HTTP 451
- `BTCUSD` **quote** — mt5:BTCUSDm:tick is 186467 min old — excluded from anchor
- `BTCUSD` **daily bars[0]** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=1d&limit=200 -> HTTP 451
- `BTCUSD` **intraday bars** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=5m&limit=288 -> HTTP 451
- `BTCUSD` **session** — no daily bars — levels and indicators unavailable
- `BTCUSD` **vwap** — no intraday source — VWAP and OR unavailable

## Warnings

- XAUUSD: primary bar source failed, using fallback yahoo:GC=F:1d
