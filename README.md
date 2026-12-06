# SOLUSD BlackBull public price feed

Public market prices only, for the Vega SOLUSD dashboard chart.

- `broker.json` — the latest BlackBull SOLUSD snapshot from cTrader (read-only): bid, ask, spread, day high/low/open, mid minus OKX, and BID candles (m1 last hour, m5 last 12h), plus a `time_utc` stamp. When the cTrader read fails it carries an `error` field instead.
- Updated every ~30 seconds by the scanner on Jonas's laptop, alongside the private scan repo.
- Contains prices only. No strategy, no signals, no trades, no personal data.
