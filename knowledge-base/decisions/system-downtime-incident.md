# System Downtime Incident — Feb 28, 2026

**Severity:** P1
**Duration:** 47 minutes (14:23 – 15:10 EST)
**Impact:** Trading system unavailable, no orders executed during window
**Post-mortem lead:** [[michael-torres]]

## Timeline
- 14:23: Database connection pool exhausted. Trading API returns 503.
- 14:25: Automated alert fires. [[michael-torres]] acknowledges.
- 14:31: Root cause identified: connection leak in new order management code (Phase 1).
- 14:42: Hotfix deployed. Pool connections begin recovering.
- 15:10: All systems nominal. Trading resumes.

## Root Cause
A database connection was not being released in an error path in the order cancellation handler. Under normal load this was not visible, but a burst of 200+ cancel requests from a single client triggered pool exhaustion.

## Impact
- 47 minutes of trading downtime
- No financial loss (no positions were at risk of liquidation)
- 3 client complaints received by [[emma-foster]]
- Reputational concern flagged by [[david-park]]

## Remediation
1. ✅ Fixed connection leak (same day)
2. ✅ Added connection pool monitoring to Grafana
3. ✅ Implemented circuit breaker for order API (prevents cascade)
4. ✅ Added load test for cancel-order path (200+ concurrent)
5. 🔄 [[michael-torres]] reviewing all Phase 1 error paths for similar issues
