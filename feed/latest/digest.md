# Feed digest — 2026-12-30T13:36:03Z

**Desk grade: RE_ANCHOR** (schema v1, run `20261230T133603Z`)

> Feed is corroboration. The live broker print remains primary truth (playbook §2b).

## XAUUSD — MAP_ONLY
- price: **3529.53** (SINGLE) as-of 2026-12-30T13:35:55Z
- session: O 3558.7 H 3583.0 L 3531.7 · gap -5.5
- prior: H 3637.7 L 3550.2 C 3564.2
- basis: bars (`yahoo:GC=F:1d`) run +5.17 (+14.6 bps) vs anchor
- ATR14: 91.2227 pts (2.581%) · RSI14: 35.9
- EMA: bearish stack (9<20<50)
- MACD: bearish (hist -6.058)
- VWAP (UTC day): 3558.1834 — price below
- ⚠ FALLBACK: bars are GC=F futures ~156 bps above spot. ATR/RSI/MACD transfer across the basis; bar-derived LEVELS do not — do not read them as spot levels

## NAS100 — RE_ANCHOR
- price: **27755.7695** (STALE) as-of 2026-12-29T21:00:00Z
- session: O 27864.5391 H 27943.5 L 27697.7598 · gap -60.0918
- prior: H 27949.2793 L 27651.7109 C 27924.6309
- ATR14: 596.2206 pts (2.148%) · RSI14: 54.22
- EMA: mixed / no clean stack
- MACD: bullish (hist 204.1893)
- VWAP (session): 27837.4302 — price below
- OR15: 27870.627–27943.498

## BTCUSD — MAP_ONLY
- price: **48567.18** (SINGLE) as-of 2026-12-30T13:36:04Z

## Data gaps

- `XAUUSD` **quote** — mt5:XAUUSDm:tick is 218438 min old — excluded from anchor
- `XAUUSD` **quote[2]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **daily bars[0]** — twelvedata: TWELVEDATA_API_KEY not set
- `XAUUSD` **proxy check** — https://api.binance.com/api/v3/ticker/price?symbol=XAUTUSDT -> HTTP 451
- `XAUUSD` **opening_range_15m** — no session open to anchor to (utc_day)
- `NAS100` **quote** — mt5:USTECm:tick is 218441 min old — excluded from anchor
- `NAS100` **quote** — cnbc:NDX:quote is 1056 min old — excluded from anchor
- `BTCUSD` **quote[0]** — https://api.binance.com/api/v3/ticker/price?symbol=BTCUSDT -> HTTP 451
- `BTCUSD` **quote** — mt5:BTCUSDm:tick is 216330 min old — excluded from anchor
- `BTCUSD` **daily bars[0]** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=1d&limit=200 -> HTTP 451
- `BTCUSD` **intraday bars** — https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=5m&limit=288 -> HTTP 451
- `BTCUSD` **session** — no daily bars — levels and indicators unavailable
- `BTCUSD` **vwap** — no intraday source — VWAP and OR unavailable

## Warnings

- XAUUSD: primary bar source failed, using fallback yahoo:GC=F:1d
