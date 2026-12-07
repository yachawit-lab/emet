# Feed digest — 2026-12-07T18:19:06Z

**Desk grade: MAP_ONLY** (schema v1, run `20261207T181906Z`)

> Feed is corroboration. The live broker print remains primary truth (playbook §2b).

## XAUUSD — MAP_ONLY
- price: **3755.45** (SINGLE) as-of 2026-12-07T18:18:53Z
- session: O 3825.6001 H 3847.8 L 3771.7 · gap +42.3
- prior: H 3821.8 L 3653.6001 C 3783.3
- basis: bars (`yahoo:GC=F:1d`) run +22.35 (+59.5 bps) vs anchor
- ATR14: 114.7813 pts (3.038%) · RSI14: 47.4
- EMA: bearish stack (9<20<50)
- MACD: bullish (hist 25.6935)
- VWAP (UTC day): 3796.2722 — price below
- ⚠ FALLBACK: bars are GC=F futures ~156 bps above spot. ATR/RSI/MACD transfer across the basis; bar-derived LEVELS do not — do not read them as spot levels

## NAS100 — MAP_ONLY
- price: **26449.807** (SINGLE) as-of 2026-12-07T18:19:07Z
- session: O 26565.418 H 26635.7305 L 26342.6465 · gap -329.9727
- prior: H 27274.0898 L 26791.5391 C 26895.3906
- basis: bars (`yahoo:^NDX:1d`) run +0.7106 (+0.3 bps) vs anchor
- ATR14: 745.8125 pts (2.82%) · RSI14: 42.34
- EMA: bearish stack (9<20<50)
- MACD: bullish (hist 113.4678)
- VWAP (session): 26478.144 — price below
- OR15: 26379.0234–26552.8027

## BTCUSD — MAP_ONLY
- price: **47941.73** (SINGLE) as-of 2026-12-07T18:19:08Z

## Data gaps

- `XAUUSD` **quote** — mt5:XAUUSDm:tick is 185601 min old — excluded from anchor
- `XAUUSD` **quote[2]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **daily bars[0]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **proxy check** — https://api.binance.com/api/v3/ticker/price?symbol=XAUTUSDT -> HTTP 451
- `XAUUSD` **opening_range_15m** — no session open to anchor to (utc_day)
- `NAS100` **quote** — mt5:USTECm:tick is 185604 min old — excluded from anchor
- `BTCUSD` **quote[0]** — https://api.binance.com/api/v3/ticker/price?symbol=BTCUSDT -> HTTP 451
- `BTCUSD` **quote** — mt5:BTCUSDm:tick is 183493 min old — excluded from anchor
- `BTCUSD` **daily bars[0]** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=1d&limit=200 -> HTTP 451
- `BTCUSD` **intraday bars** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=5m&limit=288 -> HTTP 451
- `BTCUSD` **session** — no daily bars — levels and indicators unavailable
- `BTCUSD` **vwap** — no intraday source — VWAP and OR unavailable

## Warnings

- XAUUSD: primary bar source failed, using fallback yahoo:GC=F:1d
