# CostItem

One budget line of a project, tracked through the nodes of its workflow template.

## Definition

- **Type:** Class
- **Namespace:** `project_finance.models`
- **Bases:** `models.Model`

```python
class CostItem
```

## Remarks

Stored here: what was typed or picked for the item. Derived on read: the
planned step (from the dates and the template's weights), both progress
figures, and the stage (from the actual step's node). They used to be
columns refreshed by ``save()``, so editing a template went stale on every
item that was not saved again.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [actual](attributes/actual.md) | - |
| [actual_progress](attributes/actual_progress.md) | - |
| [actual_quantity](attributes/actual_quantity.md) | - |
| [actual_step](attributes/actual_step.md) | - |
| [cash_bridge_classification](attributes/cash_bridge_classification.md) | - |
| [cost_per_unit](attributes/cost_per_unit.md) | - |
| [name](attributes/name.md) | - |
| [name_override](attributes/name_override.md) | - |
| [pillar](attributes/pillar.md) | - |
| [pillar_class](attributes/pillar_class.md) | - |
| [pl_classification](attributes/pl_classification.md) | - |
| [planned](attributes/planned.md) | - |
| [planned_progress](attributes/planned_progress.md) | - |
| [planned_step](attributes/planned_step.md) | - |
| [planned_step_override](attributes/planned_step_override.md) | - |
| [procurement_start](attributes/procurement_start.md) | - |
| [procurement_start_override](attributes/procurement_start_override.md) | - |
| [project](attributes/project.md) | - |
| [purchasing_plan](attributes/purchasing_plan.md) | - |
| [quantity](attributes/quantity.md) | - |
| [sequence_used_target_date](attributes/sequence_used_target_date.md) | - |
| [sequence_used_target_date_override](attributes/sequence_used_target_date_override.md) | - |
| [sequence_used_target_event](attributes/sequence_used_target_event.md) | - |
| [sequence_used_target_event_override](attributes/sequence_used_target_event_override.md) | - |
| [stage](attributes/stage.md) | - |
| [wbs_element](attributes/wbs_element.md) | - |

## Methods

| Method | Description |
| :--- | :--- |
| [calculate_planned_progress_at_date](methods/calculate_planned_progress_at_date.md) | - |
| [calculate_progress_from_milestones](methods/calculate_progress_from_milestones.md) | Cumulative weight up to ``target_step``. ``nodes``, when given, are the nodes of its workflow. |
| [get_milestone_for_progress](methods/get_milestone_for_progress.md) | - |
| [get_or_create_workflow_instance](methods/get_or_create_workflow_instance.md) | - |
| [get_planned_dates](methods/get_planned_dates.md) | - |
| [initialize_planned_milestone_dates](methods/initialize_planned_milestone_dates.md) | Populates the planned_date column for all milestones related to this cost item's workflow using your existing cumulative weight distribution logic. |
| [planned_step_at](methods/planned_step_at.md) | The last node whose weight-spread planned date is on or before ``target_date``. |
| [read_progress](methods/read_progress.md) | ``{item.pk: (planned_step, planned_progress, actual_progress)}`` for many items. |
| [save](methods/save.md) | - |
| [workflow_nodes](methods/workflow_nodes.md) | Nodes of the active template this item follows, in sequence. |
