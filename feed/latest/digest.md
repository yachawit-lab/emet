# Feed digest — 2026-12-28T15:28:19Z

**Desk grade: MAP_ONLY** (schema v1, run `20261228T152819Z`)

> Feed is corroboration. The live broker print remains primary truth (playbook §2b).

## XAUUSD — MAP_ONLY
- price: **3590.1001** (SINGLE) as-of 2026-12-28T15:27:52Z
- session: O 3659.7 H 3659.8999 L 3594.1001 · gap +13.0
- prior: H 3677.6001 L 3621.3999 C 3646.7
- basis: bars (`yahoo:GC=F:1d`) run +18.8999 (+52.6 bps) vs anchor
- ATR14: 94.8168 pts (2.627%) · RSI14: 40.41
- EMA: bearish stack (9<20<50)
- MACD: bullish (hist 0.2724)
- VWAP (UTC day): 3614.973 — price below
- ⚠ FALLBACK: bars are GC=F futures ~156 bps above spot. ATR/RSI/MACD transfer across the basis; bar-derived LEVELS do not — do not read them as spot levels

## NAS100 — MAP_ONLY
- price: **27813.442** (SINGLE) as-of 2026-12-28T15:28:20Z
- session: O 27814.0273 H 27859.7168 L 27651.709 · gap -189.4824
- prior: H 28118.4492 L 27938.3398 C 28003.5098
- basis: bars (`yahoo:^NDX:1d`) run -0.8111 (-0.3 bps) vs anchor
- ATR14: 623.1804 pts (2.241%) · RSI14: 54.88
- EMA: mixed / no clean stack
- MACD: bullish (hist 226.4625)
- VWAP (session): 27763.4439 — price above
- OR15: 27652.627–27815.5215

## BTCUSD — MAP_ONLY
- price: **48690.61** (SINGLE) as-of 2026-12-28T15:28:20Z

## Data gaps

- `XAUUSD` **quote** — mt5:XAUUSDm:tick is 215670 min old — excluded from anchor
- `XAUUSD` **quote[2]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **daily bars[0]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **proxy check** — https://api.binance.com/api/v3/ticker/price?symbol=XAUTUSDT -> HTTP 451
- `XAUUSD` **opening_range_15m** — no session open to anchor to (utc_day)
- `NAS100` **quote** — mt5:USTECm:tick is 215673 min old — excluded from anchor
- `BTCUSD` **quote[0]** — https://api.binance.com/api/v3/ticker/price?symbol=BTCUSDT -> HTTP 451
- `BTCUSD` **quote** — mt5:BTCUSDm:tick is 213562 min old — excluded from anchor
- `BTCUSD` **daily bars[0]** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=1d&limit=200 -> HTTP 451
- `BTCUSD` **intraday bars** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=5m&limit=288 -> HTTP 451
- `BTCUSD` **session** — no daily bars — levels and indicators unavailable
- `BTCUSD` **vwap** — no intraday source — VWAP and OR unavailable

## Warnings

- XAUUSD: primary bar source failed, using fallback yahoo:GC=F:1d
