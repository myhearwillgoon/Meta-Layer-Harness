# Post-Mortem: LUNA/UST Collapse Impact

**Date:** June 2022
**Author:** [[sarah-williams]]

## Background
In May 2022, the LUNA/UST algorithmic stablecoin collapsed, losing ~$40B in value in days. Meridian had no direct exposure but the event had significant implications.

## Impact on Meridian
- No direct loss (we never held LUNA or UST)
- Indirect impact: crypto market drawdown of ~30% affected our BTC and ETH positions
- Portfolio impact: -4.2% in May 2022
- LP concerns: multiple calls from Evergreen and Nordica requesting explanations

## Lessons Learned
1. **Algorithmic stablecoins are not stablecoins.** We will never hold algo-stable positions.
2. **Correlation spikes in crisis.** Our VaR model underestimated drawdown because it used 1-year historical correlations. Correlations spike to 1.0 in a crisis.
3. **Counterparty risk is real.** Several crypto firms (3AC, Celsius, BlockFi) failed in the aftermath. We had no exposure but it was close — we had been considering a Celsius yield account.
4. **Single asset limit.** Reduced single crypto asset limit from 15% to 10% of AUM (implemented June 2022).

## Changes Made
- Implemented monthly (not quarterly) stress tests
- Added "contagion" scenario to stress test suite
- Strengthened counterparty due diligence process
- [[sarah-williams]] hired (partly in response to this event — board wanted dedicated CRO)

## Relevance to Current Decisions
This post-mortem informed the conservative approach to [[defi-yield-strategies]]. When Alex and Rachel propose DeFi yield, the LUNA experience is why Sarah requires extensive due diligence.
