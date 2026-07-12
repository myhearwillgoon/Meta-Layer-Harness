# Data Pipeline Upgrade

**Owner:** [[wei-zhang]], [[michael-torres]]
**Status:** Complete (deployed 2026-03-05)

## What Changed
Upgraded the market data infrastructure to support [[wei-zhang]]'s new VaR model requirements:

### Data Sources
- **Primary:** Bloomberg Terminal (real-time, all asset classes)
- **Secondary:** CoinGecko API (crypto backup, free tier)
- **Tertiary:** Exchange WebSocket feeds (Coinbase, Binance)

### Improvements
- Latency: 850ms → 320ms average
- Auto-failover: if Bloomberg drops, switches to CoinGecko + exchange feeds within 5 seconds
- New monitoring dashboard (Grafana) for pipeline health
- Historical data backfill: 5 years for BTC/ETH, 2 years for altcoins

### Architecture
```
Bloomberg ─→ ┐
CoinGecko ──→ ├─→ Normalizer ─→ TimescaleDB ─→ VaR Engine
Exchange WS → ┘                              ─→ Trading UI
                                             ─→ Risk Dashboard
```

## Usage
- VaR model: queries every 4 hours
- Trading UI: real-time WebSocket feed
- Risk dashboard: 1-minute aggregations
- [[anna-kowalski]]'s attribution pipeline: daily batch
