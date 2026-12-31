# Feed digest — 2026-12-31T18:56:15Z

**Desk grade: MAP_ONLY** (schema v1, run `20261231T185615Z`)

> Feed is corroboration. The live broker print remains primary truth (playbook §2b).

## XAUUSD — MAP_ONLY
- price: **3579.99** (SINGLE) as-of 2026-12-31T18:55:58Z
- session: O 0.0 H 0.0 L 0.0 · gap -3533.6001
- prior: H 3583.0 L 3524.7 C 3533.6001
- basis: bars (`yahoo:GC=F:1d`) run +10.81 (+30.2 bps) vs anchor
- ATR14: 337.5711 pts (9.401%) · RSI14: 41.52
- EMA: bearish stack (9<20<50)
- MACD: bearish (hist -3.5613)
- ⚠ FALLBACK: bars are GC=F futures ~156 bps above spot. ATR/RSI/MACD transfer across the basis; bar-derived LEVELS do not — do not read them as spot levels

## NAS100 — MAP_ONLY
- price: **27119.244** (SINGLE) as-of 2026-12-31T18:56:16Z
- session: O 27521.291 H 27536.7168 L 27027.9375 · gap -33.8887
- prior: H 27887.6406 L 27374.3496 C 27555.1797
- basis: bars (`yahoo:^NDX:1d`) run +0.0001 (+0.0 bps) vs anchor
- ATR14: 585.7931 pts (2.16%) · RSI14: 47.89
- EMA: mixed / no clean stack
- MACD: bullish (hist 101.118)
- VWAP (session): 27222.1331 — price below
- OR15: 27342.7754–27533.1445

## BTCUSD — MAP_ONLY
- price: **49118.21** (SINGLE) as-of 2026-12-31T18:56:17Z

## Data gaps

- `XAUUSD` **quote** — mt5:XAUUSDm:tick is 220198 min old — excluded from anchor
- `XAUUSD` **quote[2]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **daily bars[0]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **intraday bars** — yahoo: unexpected payload for GC=F: 'timestamp'
- `XAUUSD` **proxy check** — https://api.binance.com/api/v3/ticker/price?symbol=XAUTUSDT -> HTTP 451
- `XAUUSD` **vwap** — no intraday source — VWAP and OR unavailable
- `NAS100` **quote** — mt5:USTECm:tick is 220201 min old — excluded from anchor
- `BTCUSD` **quote[0]** — https://api.binance.com/api/v3/ticker/price?symbol=BTCUSDT -> HTTP 451
- `BTCUSD` **quote** — mt5:BTCUSDm:tick is 218090 min old — excluded from anchor
- `BTCUSD` **daily bars[0]** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=1d&limit=200 -> HTTP 451
- `BTCUSD` **intraday bars** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=5m&limit=288 -> HTTP 451
- `BTCUSD` **session** — no daily bars — levels and indicators unavailable
- `BTCUSD` **vwap** — no intraday source — VWAP and OR unavailable

## Warnings

- XAUUSD: primary bar source failed, using fallback yahoo:GC=F:1d
