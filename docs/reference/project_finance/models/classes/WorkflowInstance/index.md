# WorkflowInstance

The workflow one cost item follows. Where it stands is ``cost_item.actual_step``.

## Definition

- **Type:** Class
- **Namespace:** `project_finance.models`
- **Bases:** `models.Model`

```python
class WorkflowInstance
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [cost_item](attributes/cost_item.md) | OneToOneField (`CASCADE`) ke `CostItem` yang menjalankan alur workflow ini. |
| [started_at](attributes/started_at.md) | DateTimeField (`auto_now_add=True`) waktu dimulainya instance workflow. |
| [workflow](attributes/workflow.md) | ForeignKey (`PROTECT`) ke `WorkflowTemplate` yang diacu instance ini. |
