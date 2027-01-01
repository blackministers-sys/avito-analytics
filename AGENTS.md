# AGENTS.md — Avito Analytics

## Scope and sources
- This repository analyzes listings, account metrics, exports and experiments. Keep data and configuration isolated from unrelated systems. Use current code, tests and relevant docs; never assume a prototype is deployed.
- Start with README.md and DATA_VALIDATION_PLAN.md; then search only the relevant module, test or doc. Use bounded excerpts, diffs, log tails and aggregate results. Reuse earlier reads; expand scope when evidence is incomplete or contradictory.
- Prefer deterministic transformations, formulas and scripts for repeated export work. Do not silently drop duplicates, guess missing values, merge overlapping row grains or invent ranking rules. Verify source totals, output metrics, time window, exceptions and calculation assumptions.

## Code map and checks
- app.py: Flask interface and routes; analytics_engine.py, vehicle_analytics.py: analytics; excel_import.py, data_validation.py: ingestion/validation; history_store.py, chat_analytics/: storage and chat analysis.
- tests/ and root test_*.py: Python regression tests; test_filters_dom.js and package.json: UI tests. .github/workflows/ contains exact dependency and test commands.
- Run applicable unit/integration tests; for export changes verify representative synthetic examples, invalid/missing values, duplicates, row-grain ambiguity and totals. For filters run npm run test:filters in an isolated environment. Never test against live customer data without explicit authorization.
- Work in a dedicated non-deployment branch; do not merge, deploy, alter production data or access, spend money or send external messages without explicit authorization. Retain independent review for high-risk changes. Report changed files, tests, evidence, uncertainty and rollback.
- Never commit secrets, credentials, personal/customer data, private exports or private project references. Avoid unrelated changes. 
