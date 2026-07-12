# Risk Framework 2026

**Owner:** [[sarah-williams]]
**Version:** 3.0
**Effective:** 2026-01-20

## Overview
Meridian's risk management framework covers market risk, credit/counterparty risk, operational risk, and (new in 2026) DeFi-specific risks.

## Market Risk
- VaR methodology: Historical simulation (1-year lookback) + GARCH adjustment (v3.2 by [[wei-zhang]])
- Calculation frequency: every 4 hours (upgraded from daily in Jan 2026)
- Stress testing: quarterly, scenarios defined by risk committee
- See [[position-size-limits]] for current limits

## DeFi Risk Categories (NEW)
1. **Smart contract risk** — protocol code vulnerabilities, audit status
2. **Bridge risk** — cross-chain transfers, bridge hacks
3. **Oracle risk** — price feed manipulation, staleness
4. **Governance risk** — protocol parameter changes by token holders
5. **Liquidity risk** — DEX pool depth, withdrawal queues

Each DeFi position must be assessed against all 5 categories before deployment. See [[compliance-crypto-guidelines]] for approval requirements.

## Counterparty Risk
- Review cadence: monthly for exposures >$10M
- Current major counterparties: Coinbase Prime, Fidelity, Deribit
- Collateral requirements: 110% for OTC derivatives

## Operational Risk
- Key person risk: documented succession for all critical roles
- System risk: see [[system-downtime-incident]] for recent example and remediation
- Business continuity: Shanghai office ([[liu-mei]]) provides timezone coverage
