# Attribution Dashboard Project

**Owner:** [[anna-kowalski]]
**Status:** In development
**Target completion:** End of March 2026

## Objective
Automate the monthly portfolio attribution reports that [[emma-foster]] sends to LPs. Currently this is a manual process taking 2 days per month.

## Architecture
```
Exchange APIs → Python ETL → PostgreSQL → Dash/Plotly Dashboard
                                       → PDF Report Generator
```

## Progress
- ✅ Data ingestion from Coinbase Prime and Fidelity APIs
- ✅ Daily P&L calculation by asset
- ✅ Factor decomposition (market, momentum, carry)
- 🔄 PDF report generation (80% complete)
- 📋 Dashboard UI (not started)

## Dependencies
- Needs access to [[wei-zhang]]'s data pipeline for market benchmarks
- Report format approved by [[emma-foster]] and [[david-park]]
- Using same server infrastructure as [[data-pipeline-upgrade]]

## Technical Debt
- Currently hardcoded to Coinbase + Fidelity. If we add Deribit derivatives, needs refactoring.
- No test coverage yet. [[anna-kowalski]] plans to add after MVP.
- PDF generation uses wkhtmltopdf which is deprecated — should migrate to WeasyPrint
