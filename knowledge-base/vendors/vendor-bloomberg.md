# Bloomberg Terminal — Vendor Contract

**Service:** Bloomberg Terminal + Data License
**Contract owner:** [[michael-torres]]
**Annual cost:** $24K per terminal × 8 terminals = $192K

## Coverage
- 4 terminals in New York (trading desk, risk, research, management)
- 3 terminals in Shanghai (trading, research, operations)
- 1 terminal for [[wei-zhang]]'s data pipeline (API access)

## Data Pipeline Integration
- Bloomberg provides primary market data feed for [[data-pipeline-upgrade]]
- API access via B-PIPE for real-time data
- Historical data access for backtesting (5-year depth)

## Contract Notes
- Renewal date: September 2026
- 2-year commitment (current term: Sep 2025 - Sep 2027)
- Early termination penalty: 50% of remaining contract value
- [[michael-torres]] negotiated 15% discount on renewal

## Issues
- [[wei-zhang]] reported occasional data gaps in Asian crypto pairs (low-liquidity tokens)
- Using CoinGecko API as backup data source (free, adequate for non-critical use)
- Bloomberg support ticket #4872 open for data gap issue
