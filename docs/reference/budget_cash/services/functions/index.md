# Functions (budget_cash.services)

| Function | Description |
| :--- | :--- |
| [ap_due_by_month](ap_due_by_month.md) | `({month: IDR}, unpaid total, open AP count, APs skipped for lack of a rate)` for one project code. |
| [cash_flows_by_project](cash_flows_by_project.md) | `{(direction, lower-case code): [(date, amount, currency, is_actual, updated)]}` for these project codes. |
| [cash_picture](cash_picture.md) | `cash_flows` is `cash_flows_by_project` of the codes of the projects a page draws, read once for all of them. |
| [current_budget](current_budget.md) | - |
| [eac_floor](eac_floor.md) | - |
| [pct](pct.md) | - |
| [project_figures](project_figures.md) | - |
| [projects_with_accounts](projects_with_accounts.md) | - |
| [wbs_gaps](wbs_gaps.md) | The judgements an IPP line's WBS node cannot support yet, in the order the tab lists them. |
| [wbs_picture](wbs_picture.md) | How much of the project's WBS is filled in the ERP, as the last WBS sync stored it, and what each IPP line cannot be judged on because of it. |
