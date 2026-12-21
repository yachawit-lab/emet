# Feed digest — 2026-12-21T21:33:04Z

**Desk grade: RE_ANCHOR** (schema v1, run `20261221T213304Z`)

> Feed is corroboration. The live broker print remains primary truth (playbook §2b).

## XAUUSD — MAP_ONLY
- price: **3618.1799** (SINGLE) as-of 2026-12-21T21:32:35Z
- session: O 3677.8999 H 3708.0 L 3629.1001 · gap +0.0
- prior: H 3731.8 L 3644.2 C 3677.8999
- basis: bars (`yahoo:GC=F:1d`) run +18.3201 (+50.6 bps) vs anchor
- ATR14: 106.0996 pts (2.918%) · RSI14: 41.01
- EMA: bearish stack (9<20<50)
- MACD: bullish (hist 6.265)
- VWAP (UTC day): 3655.3059 — price below
- proxy check: XAUT (tokenized gold) 3605.1 (-36.2 bps) — ok
- ⚠ FALLBACK: bars are GC=F futures ~156 bps above spot. ATR/RSI/MACD transfer across the basis; bar-derived LEVELS do not — do not read them as spot levels

## NAS100 — RE_ANCHOR
- price: **27897.916** (STALE) as-of 2026-12-21T21:33:05Z
- session: O 27916.1699 H 28038.5957 L 27682.3125 · gap +89.4102
- prior: H 27838.7891 L 27245.5293 C 27826.7598
- basis: bars (`yahoo:^NDX:1d`) run +0.0 (+0.0 bps) vs anchor
- ATR14: 696.4742 pts (2.497%) · RSI14: 56.47
- EMA: mixed / no clean stack
- MACD: bullish (hist 225.9296)
- VWAP (session): 27801.6889 — price above
- OR15: 27828.3613–28036.4668
- ⚠ US equities closed — outside 13:30–20:00 UTC (now 21:33)

## BTCUSD — SIZEABLE
- price: **44846.48** (VERIFIED) as-of 2026-12-21T21:33:06Z
- session: O 46442.96 H 46472.66 L 44468.0 · gap -0.01
- prior: H 47442.16 L 45738.0 C 46442.97
- basis: bars (`binance:BTCUSDT:1d`) run +0.01 (+0.0 bps) vs anchor
- ATR14: 2841.4626 pts (6.336%) · RSI14: 33.43
- EMA: bearish stack (9<20<50)
- MACD: bullish (hist 668.5273)
- VWAP (rolling 24h): 45391.5799 — price below

## Data gaps

- `XAUUSD` **quote** — mt5:XAUUSDm:tick is 205955 min old — excluded from anchor
- `XAUUSD` **quote[2]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **daily bars[0]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **opening_range_15m** — no session open to anchor to (utc_day)
- `NAS100` **quote** — mt5:USTECm:tick is 205958 min old — excluded from anchor
- `NAS100` **price_freshness** — US equities closed — outside 13:30–20:00 UTC (now 21:33)
- `BTCUSD` **quote** — mt5:BTCUSDm:tick is 203847 min old — excluded from anchor
- `BTCUSD` **opening_range_15m** — no session open to anchor to (rolling_24h)

## Warnings

- XAUUSD: primary bar source failed, using fallback yahoo:GC=F:1d
