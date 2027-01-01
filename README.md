# Avito Analytics

Tools for analyzing listing and account metrics, validating exports and testing hypotheses. Scope and production readiness depend on the checked-out revision.

## Development navigation

- [AGENTS.md](AGENTS.md): focused workflow, data quality and safety rules.
- [DATA_VALIDATION_PLAN.md](DATA_VALIDATION_PLAN.md): handling ambiguous row grain, duplicates, missing values and totals.
- `app.py`: Flask routes/UI; `analytics_engine.py`, `vehicle_analytics.py`: calculations; `excel_import.py`, `data_validation.py`: validation; `history_store.py`, `chat_analytics/`: storage and chat analysis.
- `.github/workflows/`: authoritative dependency and CI commands. Run applicable tests in an isolated environment; do not use production data.

Use a dedicated branch and reviewable changes. Do not deploy from a documentation task. No private customer data or credentials in the repository.
