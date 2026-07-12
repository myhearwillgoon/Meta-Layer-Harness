# Business Continuity Plan

**Owner:** [[michael-torres]], [[james-morrison]]
**Last tested:** 2025-10-15
**Next test:** 2026-04-15

## Scenarios & Response

### Scenario 1: New York Office Unavailable
- Shanghai office assumes primary operations
- [[liu-mei]] becomes interim operations lead
- Trading continues via remote access (all systems cloud-hosted)
- [[chen-hao]] and [[wang-li]] cover US hours temporarily
- Target recovery: full remote operations within 4 hours

### Scenario 2: Primary Custodian Failure
- Trigger: Coinbase Prime becomes unavailable
- Response: halt new trades, existing positions held at Fidelity (40% of assets)
- [[alex-chen]] to execute emergency asset transfer plan
- Target: 80% of assets accessible within 48 hours

### Scenario 3: Key Person Unavailability
| Person | Backup | Authority Limit |
|--------|--------|-----------------|
| [[david-park]] | [[sarah-williams]] | All except LP commitments >$50M |
| [[alex-chen]] | [[anna-kowalski]] | Trade execution only, no new positions |
| [[sarah-williams]] | [[wei-zhang]] | Risk monitoring, no limit changes |
| [[michael-torres]] | External MSP (Kaseya) | IT operations only |

### Scenario 4: Cyber Attack
- Immediate: isolate affected systems, revoke compromised credentials
- [[michael-torres]] leads incident response
- [[james-morrison]] handles regulatory notification (24-hour requirement for certain breaches)
- External IR firm on retainer: CrowdStrike

## Communication Chain
1. [[michael-torres]] → [[david-park]] (immediate)
2. [[david-park]] → Board ([[board-victoria-santos]]) (within 2 hours)
3. [[james-morrison]] → Regulators (within required timeframe)
4. [[emma-foster]] → LPs (within 24 hours, if material)
