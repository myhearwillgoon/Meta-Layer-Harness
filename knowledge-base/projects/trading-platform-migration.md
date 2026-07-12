# Trading Platform Migration

**Project lead:** [[michael-torres]]
**Sponsor:** [[david-park]]
**Status:** Phase 2 in progress

## Timeline

| Phase | Scope | Status | Target Date |
|-------|-------|--------|-------------|
| Phase 1 | Order management system | ✅ Complete | Feb 1 (done) |
| Phase 2 | Execution engine | 🔄 Testing | April 15 |
| Phase 3 | Reporting dashboard | 📋 Design | May 30 |

## Phase 2 Details
- Migrating from legacy FIX-based execution to new REST/WebSocket hybrid
- [[chen-hao]] involved in UAT — found 3 UI issues (all fixed)
- Load testing: handles 500 orders/second (2x our peak volume)
- Fallback: old system remains live as hot standby for 30 days post-migration

## Dependencies
- [[wei-zhang]]'s data pipeline must be integrated for real-time P&L
- [[sarah-williams]] requires risk checks on new execution path before go-live
- [[james-morrison]] needs compliance logging on all order types

## Budget
- Total: $1.2M (infra + vendor + internal time)
- Spent: $680K (Phase 1 + Phase 2 to date)
- Remaining: $520K (within approved budget)
