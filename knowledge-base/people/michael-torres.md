# Michael Torres

**Role:** Head of Technology
**Location:** New York
**Reports to:** [[david-park]]

Michael oversees all technology infrastructure including trading systems, data pipelines, and security. Previously VP of Engineering at Citadel Securities. Joined Meridian in 2023.

## 2026-03-15 -- Trading platform migration

Leading the [[trading-platform-migration]] project. Current status:
- Phase 1 (order management): complete, live since Feb 1
- Phase 2 (execution engine): in testing, target go-live April 15
- Phase 3 (reporting dashboard): design phase, target May 30
- Working with [[wei-zhang]] on integrating the new data pipeline

## 2026-03-02 -- Incident post-mortem

Published post-mortem for the Feb 28 trading system outage (see [[system-downtime-incident]]). Root cause: database connection pool exhaustion during a high-volume period. Fix deployed: increased pool size, added circuit breakers, improved monitoring.

## 2026-02-10 -- Security audit

Completed annual penetration test with CrowdStrike. No critical findings. Two medium-severity items addressed within 48 hours. Report shared with [[james-morrison]] for compliance records.
