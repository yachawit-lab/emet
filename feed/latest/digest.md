# Feed digest — 2026-12-15T14:58:10Z

**Desk grade: MAP_ONLY** (schema v1, run `20261215T145810Z`)

> Feed is corroboration. The live broker print remains primary truth (playbook §2b).

## XAUUSD — MAP_ONLY
- price: **3695.03** (SINGLE) as-of 2026-12-15T14:58:03Z
- session: O 3686.1001 H 3734.5 L 3673.3 · gap -3.5
- prior: H 3770.5 L 3675.8 C 3689.6001
- basis: bars (`yahoo:GC=F:1d`) run +16.0701 (+43.5 bps) vs anchor
- ATR14: 109.6694 pts (2.955%) · RSI14: 43.26
- EMA: bearish stack (9<20<50)
- MACD: bullish (hist 17.7582)
- VWAP (UTC day): 3714.7296 — price below
- ⚠ FALLBACK: bars are GC=F futures ~156 bps above spot. ATR/RSI/MACD transfer across the basis; bar-derived LEVELS do not — do not read them as spot levels

## NAS100 — MAP_ONLY
- price: **26032.413** (SINGLE) as-of 2026-12-15T14:58:11Z
- session: O 26196.8242 H 26245.0195 L 26014.252 · gap +245.1934
- prior: H 26700.7207 L 25947.6094 C 25951.6309
- basis: bars (`yahoo:^NDX:1d`) run +1.3507 (+0.5 bps) vs anchor
- ATR14: 689.0036 pts (2.647%) · RSI14: 41.36
- EMA: bearish stack (9<20<50)
- MACD: bearish (hist -4.6396)
- VWAP (session): 26143.208 — price below
- OR15: 26111.8262–26236.6465

## BTCUSD — MAP_ONLY
- price: **45024.53** (SINGLE) as-of 2026-12-15T14:58:11Z

## Data gaps

- `XAUUSD` **quote** — mt5:XAUUSDm:tick is 196920 min old — excluded from anchor
- `XAUUSD` **quote[2]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **daily bars[0]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **proxy check** — https://api.binance.com/api/v3/ticker/price?symbol=XAUTUSDT -> HTTP 451
- `XAUUSD` **opening_range_15m** — no session open to anchor to (utc_day)
- `NAS100` **quote** — mt5:USTECm:tick is 196923 min old — excluded from anchor
- `BTCUSD` **quote[0]** — https://api.binance.com/api/v3/ticker/price?symbol=BTCUSDT -> HTTP 451
- `BTCUSD` **quote** — mt5:BTCUSDm:tick is 194812 min old — excluded from anchor
- `BTCUSD` **daily bars[0]** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=1d&limit=200 -> HTTP 451
- `BTCUSD` **intraday bars** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=5m&limit=288 -> HTTP 451
- `BTCUSD` **session** — no daily bars — levels and indicators unavailable
- `BTCUSD` **vwap** — no intraday source — VWAP and OR unavailable

## Warnings

- XAUUSD: primary bar source failed, using fallback yahoo:GC=F:1d
