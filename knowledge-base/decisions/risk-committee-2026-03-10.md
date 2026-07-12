# Risk Committee — March 10, 2026

**Attendees:** [[sarah-williams]] (chair), [[alex-chen]], [[wei-zhang]] (via video), [[wang-li]] (via video)

## Agenda & Outcomes

### 1. VaR Model v3.2 Approval
- [[wei-zhang]] presented backtesting results
- v3.2 breach rate: 4.8% (v3.1: 6.2%, target: 5.0%)
- Committee approved for production deployment
- Action: [[wei-zhang]] to deploy by March 18

### 2. Counterparty Review
- Reviewed [[counterparty-exposure]]
- Coinbase Prime: largest at $45M, within limits
- Lido: $73M smart contract exposure — discussed whether protocol exposure should have different limits than corporate counterparty limits
- **Decision:** Create new "protocol exposure" category, limit at 5% of AUM. Lido at 3.4%, OK.

### 3. BTC Concentration
- BTC is 55% of crypto book ($172M of $315M total)
- [[sarah-williams]]: approaching uncomfortable concentration levels
- [[alex-chen]]: BTC is the lowest-risk crypto asset, concentration is intentional
- **Decision:** Flag for IC discussion. No forced rebalancing, but monitor closely.

### 4. Asia Hours Risk Coverage
- [[wang-li]] reported 3 VaR alerts in February — all handled per procedure
- Proposed increasing VaR calculation frequency during Asia hours
- **Decision:** Evaluate after v3.2 deployment (compute cost may be a factor)

## Next Meeting
April 10, 2026
