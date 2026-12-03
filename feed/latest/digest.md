# Feed digest — 2026-12-03T13:42:26Z

**Desk grade: RE_ANCHOR** (schema v1, run `20261203T134226Z`)

> Feed is corroboration. The live broker print remains primary truth (playbook §2b).

## XAUUSD — MAP_ONLY
- price: **3767.1299** (SINGLE) as-of 2026-12-03T13:42:13Z
- session: O 3633.0 H 3803.5 L 3662.8999 · gap -46.5
- prior: H 3706.0 L 3594.8 C 3679.5
- basis: bars (`yahoo:GC=F:1d`) run +25.8701 (+68.7 bps) vs anchor
- ATR14: 113.8682 pts (3.002%) · RSI14: 48.23
- EMA: bearish stack (9<20<50)
- MACD: bullish (hist 12.7416)
- VWAP (UTC day): 3730.6786 — price above
- ⚠ FALLBACK: bars are GC=F futures ~156 bps above spot. ATR/RSI/MACD transfer across the basis; bar-derived LEVELS do not — do not read them as spot levels

## NAS100 — RE_ANCHOR
- price: **27367.5547** (STALE) as-of 2026-12-02T21:00:00Z
- session: O 27374.3105 H 27511.2305 L 27202.1191 · gap -149.459
- prior: H 27570.9297 L 27103.3809 C 27523.7695
- ATR14: 776.8698 pts (2.839%) · RSI14: 48.43
- EMA: bearish stack (9<20<50)
- MACD: bullish (hist 147.4666)
- VWAP (session): 27379.6662 — price above
- OR15: 27257.3203–27419.6309

## BTCUSD — MAP_ONLY
- price: **51548.69** (SINGLE) as-of 2026-12-03T13:42:28Z

## Data gaps

- `XAUUSD` **quote** — mt5:XAUUSDm:tick is 179564 min old — excluded from anchor
- `XAUUSD` **quote[2]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **daily bars[0]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **proxy check** — https://api.binance.com/api/v3/ticker/price?symbol=XAUTUSDT -> HTTP 451
- `XAUUSD` **opening_range_15m** — no session open to anchor to (utc_day)
- `NAS100` **quote** — mt5:USTECm:tick is 179567 min old — excluded from anchor
- `NAS100` **quote** — cnbc:NDX:quote is 1062 min old — excluded from anchor
- `BTCUSD` **quote[0]** — https://api.binance.com/api/v3/ticker/price?symbol=BTCUSDT -> HTTP 451
- `BTCUSD` **quote** — mt5:BTCUSDm:tick is 177456 min old — excluded from anchor
- `BTCUSD` **daily bars[0]** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=1d&limit=200 -> HTTP 451
- `BTCUSD` **intraday bars** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=5m&limit=288 -> HTTP 451
- `BTCUSD` **session** — no daily bars — levels and indicators unavailable
- `BTCUSD` **vwap** — no intraday source — VWAP and OR unavailable

## Warnings

- XAUUSD: primary bar source failed, using fallback yahoo:GC=F:1d
