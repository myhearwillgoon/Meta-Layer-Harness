# Crypto Compliance Guidelines

**Owner:** [[james-morrison]]
**Version:** 4.1
**Last updated:** 2026-03-01

## Custody Requirements
- Maximum $5M per cold wallet address
- Minimum 2-of-3 multisig for all cold storage
- Approved custodians: Coinbase Prime, Fidelity Digital Assets
- Self-custody only for operational amounts (<$500K)

## Trading Approvals

| Trade Type | Threshold | Approval Required |
|-----------|-----------|-------------------|
| Spot buy/sell | <$500K | [[alex-chen]] or [[chen-hao]] |
| Spot buy/sell | $500K-$5M | [[alex-chen]] + [[sarah-williams]] |
| Spot buy/sell | >$5M | [[alex-chen]] + [[david-park]] |
| OTC block trade | Any size | [[alex-chen]] + [[james-morrison]] |
| DeFi interaction | Any size | Pre-approval from compliance |
| New token listing | Any | Investment committee |

## KYT (Know Your Transaction)
- All incoming transactions screened via Chainalysis
- Flagged transactions: freeze + escalate to [[james-morrison]] within 1 hour
- Monthly transaction audit by compliance team

## Reporting
- Daily: position summary to [[sarah-williams]]
- Weekly: transaction log to [[james-morrison]]
- Monthly: full compliance report to [[david-park]]
- Quarterly: regulatory filing preparation
