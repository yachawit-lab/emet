# Feed digest — 2026-12-17T17:17:33Z

**Desk grade: MAP_ONLY** (schema v1, run `20261217T171733Z`)

> Feed is corroboration. The live broker print remains primary truth (playbook §2b).

## XAUUSD — MAP_ONLY
- price: **3688.26** (SINGLE) as-of 2026-12-17T17:17:07Z
- session: O 3675.7 H 3718.2 L 3671.0 · gap +36.8999
- prior: H 3727.2 L 3632.7 C 3638.8
- basis: bars (`yahoo:GC=F:1d`) run +18.44 (+50.0 bps) vs anchor
- ATR14: 108.0682 pts (2.915%) · RSI14: 44.89
- EMA: bearish stack (9<20<50)
- MACD: bullish (hist 11.791)
- VWAP (UTC day): 3695.7272 — price above
- ⚠ FALLBACK: bars are GC=F futures ~156 bps above spot. ATR/RSI/MACD transfer across the basis; bar-derived LEVELS do not — do not read them as spot levels

## NAS100 — MAP_ONLY
- price: **27225.757** (SINGLE) as-of 2026-12-17T17:17:33Z
- session: O 26744.6094 H 27281.7266 L 26715.6602 · gap +491.9297
- prior: H 26359.2891 L 25786.4805 C 26252.6797
- basis: bars (`yahoo:^NDX:1d`) run +0.2313 (+0.1 bps) vs anchor
- ATR14: 723.34 pts (2.657%) · RSI14: 51.98
- EMA: bearish stack (9<20<50)
- MACD: bullish (hist 78.4341)
- VWAP (session): 27047.5827 — price above
- OR15: 26715.6602–26903.4512

## BTCUSD — MAP_ONLY
- price: **46077.02** (SINGLE) as-of 2026-12-17T17:17:34Z

## Data gaps

- `XAUUSD` **quote** — mt5:XAUUSDm:tick is 199940 min old — excluded from anchor
- `XAUUSD` **quote[2]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **daily bars[0]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **proxy check** — https://api.binance.com/api/v3/ticker/price?symbol=XAUTUSDT -> HTTP 451
- `XAUUSD` **opening_range_15m** — no session open to anchor to (utc_day)
- `NAS100` **quote** — mt5:USTECm:tick is 199943 min old — excluded from anchor
- `BTCUSD` **quote[0]** — https://api.binance.com/api/v3/ticker/price?symbol=BTCUSDT -> HTTP 451
- `BTCUSD` **quote** — mt5:BTCUSDm:tick is 197832 min old — excluded from anchor
- `BTCUSD` **daily bars[0]** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=1d&limit=200 -> HTTP 451
- `BTCUSD` **intraday bars** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=5m&limit=288 -> HTTP 451
- `BTCUSD` **session** — no daily bars — levels and indicators unavailable
- `BTCUSD` **vwap** — no intraday source — VWAP and OR unavailable

## Warnings

- XAUUSD: primary bar source failed, using fallback yahoo:GC=F:1d
