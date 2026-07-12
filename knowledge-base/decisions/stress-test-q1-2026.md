# Stress Test Results — Q1 2026

**Prepared by:** [[sarah-williams]], [[wei-zhang]]
**Date:** 2026-02-15

## Scenarios Tested

### Scenario 1: Crypto Winter
- BTC: -40%, ETH: -50%, SOL: -60%
- Impact on firm equity: -6.1%
- Status: **Within tolerance** (10% threshold)

### Scenario 2: Rate Shock
- 200bps rate increase across the curve
- Impact on firm equity: -2.2%
- Status: **Within tolerance**

### Scenario 3: Combined Stress (Worst Case)
- Crypto winter + rate shock simultaneously
- Impact on firm equity: -8.3%
- Status: **Within tolerance but approaching threshold**
- [[sarah-williams]] note: "We have 1.7% buffer. If crypto allocation increases, this scenario breaches. This is why the 15% ceiling matters."

### Scenario 4: Counterparty Failure
- Largest counterparty (Coinbase Prime) becomes insolvent
- Direct exposure loss: $45M (2.1% of AUM)
- Collateral recovery estimate: 60-80%
- Net impact: 0.4-0.8% of equity
- Status: **Within tolerance**

## Actions
- Maintain current allocation limits
- [[wei-zhang]] to add Scenario 3 as a continuous monitor (alert if buffer < 1%)
- Review counterparty exposure limits at next [[risk-committee-2026-03-10]]
