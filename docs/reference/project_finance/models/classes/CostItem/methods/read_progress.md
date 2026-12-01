# read_progress

``{item.pk: (planned_step, planned_progress, actual_progress)}`` for many items.

## Definition

- **Type:** Method
- **Namespace:** `project_finance.models`
- **Class:** `CostItem`

```python
def read_progress(items, on_date, templates=None)
```

## Remarks

Same values as the properties, with each template's nodes read once
instead of once per item: a hand-picked planned step wins, otherwise
the one ``on_date`` reaches. ``templates`` is a ``WorkflowTemplate.active_with_nodes``
cache the caller may share. Items need ``actual_step`` and
``planned_step_override`` loaded with them.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `items` | - | - |
| `on_date` | - | - |
| `templates` | - | `None` |
