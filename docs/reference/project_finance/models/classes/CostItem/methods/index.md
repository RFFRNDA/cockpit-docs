# Methods (CostItem)

| Method | Description |
| :--- | :--- |
| [calculate_planned_progress_at_date](calculate_planned_progress_at_date.md) | - |
| [calculate_progress_from_milestones](calculate_progress_from_milestones.md) | Cumulative weight up to ``target_step``. ``nodes``, when given, are the nodes of its workflow. |
| [get_milestone_for_progress](get_milestone_for_progress.md) | - |
| [get_or_create_workflow_instance](get_or_create_workflow_instance.md) | - |
| [get_planned_dates](get_planned_dates.md) | - |
| [initialize_planned_milestone_dates](initialize_planned_milestone_dates.md) | Populates the planned_date column for all milestones related to this cost item's workflow using your existing cumulative weight distribution logic. |
| [planned_step_at](planned_step_at.md) | The last node whose weight-spread planned date is on or before ``target_date``. |
| [read_progress](read_progress.md) | ``{item.pk: (planned_step, planned_progress, actual_progress)}`` for many items. |
| [save](save.md) | - |
| [workflow_nodes](workflow_nodes.md) | Nodes of the active template this item follows, in sequence. |
