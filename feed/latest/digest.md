# Feed digest — 2026-12-17T12:16:42Z

**Desk grade: RE_ANCHOR** (schema v1, run `20261217T121642Z`)

> Feed is corroboration. The live broker print remains primary truth (playbook §2b).

## XAUUSD — MAP_ONLY
- price: **3678.03** (SINGLE) as-of 2026-12-17T12:16:37Z
- session: O 3675.7 H 3706.1001 L 3671.0 · gap +36.8999
- prior: H 3727.2 L 3632.7 C 3638.8
- basis: bars (`yahoo:GC=F:1d`) run +19.97 (+54.3 bps) vs anchor
- ATR14: 107.2039 pts (2.899%) · RSI14: 44.22
- EMA: bearish stack (9<20<50)
- MACD: bullish (hist 11.2358)
- VWAP (UTC day): 3695.1334 — price above
- ⚠ FALLBACK: bars are GC=F futures ~156 bps above spot. ATR/RSI/MACD transfer across the basis; bar-derived LEVELS do not — do not read them as spot levels

## NAS100 — RE_ANCHOR
- price: **26252.6816** (STALE) as-of 2026-12-16T21:00:00Z
- session: O 26119.0996 H 26359.2891 L 25786.4805 · gap +390.6191
- prior: H 26245.0195 L 25725.8594 C 25728.4805
- ATR14: 699.8241 pts (2.666%) · RSI14: 44.12
- EMA: bearish stack (9<20<50)
- MACD: bearish (hist -2.0646)
- VWAP (session): 26041.7049 — price above
- OR15: 26015.834–26125.5781
- ⚠ US equities closed — outside 13:30–20:00 UTC (now 12:16)

## BTCUSD — MAP_ONLY
- price: **45719.79** (SINGLE) as-of 2026-12-17T12:16:45Z

## Data gaps

- `XAUUSD` **quote** — mt5:XAUUSDm:tick is 199639 min old — excluded from anchor
- `XAUUSD` **quote[2]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **daily bars[0]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **proxy check** — https://api.binance.com/api/v3/ticker/price?symbol=XAUTUSDT -> HTTP 451
- `XAUUSD` **opening_range_15m** — no session open to anchor to (utc_day)
- `NAS100` **quote** — mt5:USTECm:tick is 199642 min old — excluded from anchor
- `NAS100` **quote** — cnbc:NDX:quote is 977 min old — excluded from anchor
- `NAS100` **price_freshness** — US equities closed — outside 13:30–20:00 UTC (now 12:16)
- `BTCUSD` **quote[0]** — https://api.binance.com/api/v3/ticker/price?symbol=BTCUSDT -> HTTP 451
- `BTCUSD` **quote** — mt5:BTCUSDm:tick is 197531 min old — excluded from anchor
- `BTCUSD` **daily bars[0]** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=1d&limit=200 -> HTTP 451
- `BTCUSD` **intraday bars** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=5m&limit=288 -> HTTP 451
- `BTCUSD` **session** — no daily bars — levels and indicators unavailable
- `BTCUSD` **vwap** — no intraday source — VWAP and OR unavailable

## Warnings

- XAUUSD: primary bar source failed, using fallback yahoo:GC=F:1d
