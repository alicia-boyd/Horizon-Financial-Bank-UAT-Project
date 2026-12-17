# Horizon UAT Assistant — Changelog

Fictional portfolio prototype · rule-based automation · no live AI.

## v2.2 — 2026-12-14
- Corrected rate chart data, visible HOLD styling and zero-value bars (APP-032–034).
- Seven desktop verification observations passed, including a controlled sandbox add/discard and disabled release approval.
- Sixteen current JavaScript logic assertions passed; see the regression workbook.

## v2.1 — 2026-12-14
- Startup initialization, BR/FR import validation, scoped sandbox copies, conservative eligibility recommendation and independent priority preservation (APP-027–031).
- Blocked and Not Run excluded from completed execution; governance gate retained.
- DEF-005 restored to P1 - Critical / High severity.

## v2.0 — 2026-12-14
- Introduced FDD-aware rule analysis, supplemental suggestions, improved dashboard and traceability, separate execution attempts, defect priority, regression fields, stakeholder matrix, residual risks and recommendation register (APP-001–026).
- Not all enhancements were fully verified; the application register records individual dispositions.

## v1 — initial prototype
- Ten modules; synchronized 25-case baseline with five simulated failures, five closed defects and five successful retests.

## Known limitations
- Targeted tests only; original Claude 85-check suite not rerun.
- APP-009: recommendation deduplication can combine findings with the same title/run. APP-012: traceability still uses test type labels for some gap checks. APP-020: source review indicates a passing retest with regression Not Run can close a defect; not reproduced through UI.
- Exact named pre-enhancement backup not available; synchronized JSON validated instead. Post-change hash screenshot not captured.
- No production system, live AI, formal security/compliance review or concurrent-submission test.
- Baseline: 25 planned/executed, 80% initial, 100% effective, five closed defects; exit criteria MET; simulated release HOLD.

See Application_Defect_Log.xlsx and Regression_Test_Results.xlsx for scope and evidence.
