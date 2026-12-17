# Feed digest — 2026-12-17T18:40:44Z

**Desk grade: MAP_ONLY** (schema v1, run `20261217T184044Z`)

> Feed is corroboration. The live broker print remains primary truth (playbook §2b).

## XAUUSD — MAP_ONLY
- price: **3707.1001** (SINGLE) as-of 2026-12-17T18:40:37Z
- session: O 3675.7 H 3739.1001 L 3671.0 · gap +36.8999
- prior: H 3727.2 L 3632.7 C 3638.8
- basis: bars (`yahoo:GC=F:1d`) run +21.8999 (+59.1 bps) vs anchor
- ATR14: 109.5611 pts (2.938%) · RSI14: 46.53
- EMA: bearish stack (9<20<50)
- MACD: bullish (hist 13.2141)
- VWAP (UTC day): 3700.5419 — price above
- ⚠ FALLBACK: bars are GC=F futures ~156 bps above spot. ATR/RSI/MACD transfer across the basis; bar-derived LEVELS do not — do not read them as spot levels

## NAS100 — MAP_ONLY
- price: **27325.093** (SINGLE) as-of 2026-12-17T18:40:44Z
- session: O 26744.6094 H 27335.6348 L 26715.6602 · gap +491.9297
- prior: H 26359.2891 L 25786.4805 C 26252.6797
- basis: bars (`yahoo:^NDX:1d`) run -8.0266 (-2.9 bps) vs anchor
- ATR14: 727.1906 pts (2.662%) · RSI14: 52.6
- EMA: bearish stack (9<20<50)
- MACD: bullish (hist 84.2465)
- VWAP (session): 27098.4554 — price above
- OR15: 26715.6602–26903.4512

## BTCUSD — MAP_ONLY
- price: **46127.21** (SINGLE) as-of 2026-12-17T18:40:45Z

## Data gaps

- `XAUUSD` **quote** — mt5:XAUUSDm:tick is 200023 min old — excluded from anchor
- `XAUUSD` **quote[2]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **daily bars[0]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **proxy check** — https://api.binance.com/api/v3/ticker/price?symbol=XAUTUSDT -> HTTP 451
- `XAUUSD` **opening_range_15m** — no session open to anchor to (utc_day)
- `NAS100` **quote** — mt5:USTECm:tick is 200026 min old — excluded from anchor
- `BTCUSD` **quote[0]** — https://api.binance.com/api/v3/ticker/price?symbol=BTCUSDT -> HTTP 451
- `BTCUSD` **quote** — mt5:BTCUSDm:tick is 197915 min old — excluded from anchor
- `BTCUSD` **daily bars[0]** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=1d&limit=200 -> HTTP 451
- `BTCUSD` **intraday bars** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=5m&limit=288 -> HTTP 451
- `BTCUSD` **session** — no daily bars — levels and indicators unavailable
- `BTCUSD` **vwap** — no intraday source — VWAP and OR unavailable

## Warnings

- XAUUSD: primary bar source failed, using fallback yahoo:GC=F:1d
