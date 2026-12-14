# PRJ-001 | Reusable data extracts

All CSV files are UTF-8, comma-delimited, with headers. They contain synthetic data only. They are frozen release snapshots of the Excel workbooks, not a live database. All financial amounts are SAR; schedule and checkpoint values are relative calendar days, not actual calendar dates. Fractions are decimals between 0 and 1. Stable IDs are used for subsequent portfolio projects.

| CSV file | Grain and key | Contents / important fields |
|---|---|---|
| `work_packages.csv` | One row per project + work_package_id (14) | WBS code, owner role, planned/actual starts and finishes, predecessor IDs, baseline cost and acceptance evidence. |
| `cost_inputs.csv` | One source cost line per project + work_package_id + item (23) | Cost category, quantity, unit cost, baseline total and original financial worksheet cell. |
| `checkpoint_tasks.csv` | One row per project + checkpoint_day + work_package_id (42) | Days 40, 80 and 120; cumulative actual cost, BAC, planned and earned fractions, PV and EV. Never sum cumulative facts across checkpoint days. |
| `risks.csv` | One row per project + risk_id (8) | Work-package or post-launch reference, probability, impact, initial/residual score, response, disposition and linked ID. |
| `execution_log.csv` | One row per project + log_id (10) | Type (issue/action/change), owner, raised/due/closed days, related IDs, status, resolution and meeting ID. |
| `meeting_minutes.csv` | One row per project + meeting_id (3) | Participants by role, agenda, findings, actions and next gate. |
| `readiness.csv` | One row per project + check_id (10) | Mandatory check, acceptance owner, pass day and simulated evidence. |
| `benefits.csv` | One row per project + benefit_id (4) | Target, measurement method, owner, review cadence and not-measured status. |
| `financial_cash_flow.csv` | One row per project + operating_year (6) | Year 0 initial investment, Years 1–5 operating cash flows, cumulative cash. |
| `stakeholders.csv` | One row per project + stakeholder_id (11) | Role, power, interest, engagement, expectation, cadence and owner. |

## Relationships and calculations

- Join `checkpoint_tasks` to `work_packages` on `(project_id, work_package_id)`. Select one checkpoint before aggregating BAC, PV, EV or actual cost. BAC is repeated per checkpoint for calculation convenience.
- Aggregate `cost_inputs.baseline_total_sar` by WBS ID and reconcile to the BAC in `work_packages`. The baseline is the release snapshot from the financial workbook; it is not updated automatically when a separate workbook changes.
- `execution_log.meeting_id` links to `meeting_minutes`; `related_id` may contain more than one ID separated by semicolons. `predecessor_ids` and selected work-package references may also contain lists; split and normalise them into bridge tables if needed. `Post-launch` refers to a business-owned risk outside the WBS.
- `PV = BAC × planned completion fraction`; `EV = BAC × earned completion fraction`; `CV = EV − AC`; `SV = EV − PV`; `CPI = EV / AC`; `SPI = EV / PV`. Handle zero denominators as not applicable when extending this model.
- Initial investment at Year 0 is separate from the day-based cost delivery simulation. Financial forecast years are relative to the branch's operating start and are not checkpoint days.
- Checkpoint cost and progress are cumulative and simulated. No operational benefit actuals are included; `Not measured` is an intentional status.

For PRJ-002, load only the needed tables into Power BI and use a checkpoint dimension to prevent double counting. For PRJ-003–006, reuse IDs and source definitions, expanding requirements or schemas only when those projects start.
