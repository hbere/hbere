### Hal Beresford

I build forecasting systems. For the past several months that's meant a solo,
end-to-end automated system that forecasts real-world events and trades them on
[Kalshi](https://kalshi.com) — about thirty probabilistic pipelines, ~250K lines
of Python, running unattended and reconciling live orders daily.

The models stay private; the engineering underneath them doesn't:

- **[kalshi-transport](https://github.com/hbere/kalshi-transport)** — the
  strategy-free transport layer: RSA-PSS signing, a resilient REST client,
  exact fee math, crash-safe idempotent order submission, and WebSocket
  sequence-gap recovery. Fully tested, typed, CI-green.
- **[Backtesting a prediction-market strategy without fooling yourself](https://github.com/hbere/kalshi-transport/blob/main/docs/backtesting.md)**
  — the evaluation discipline behind the system: point-in-time data, exact
  fees, capacity limits, false-discovery control, event-block bootstraps.

More at **[halberesford.com](https://halberesford.com)** ·
[LinkedIn](https://www.linkedin.com/in/halberesford)
