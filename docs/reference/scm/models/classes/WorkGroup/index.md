# WorkGroup

One work group of a project's Material Progress, on the WBS node it sits on.

## Definition

- **Type:** Class
- **Namespace:** `scm.models`
- **Bases:** `models.Model`

```python
class WorkGroup
```

## Remarks

Kept only for its name and node: an IPP line's materials take the lead time of
the work groups on the IPP line's own WBS node. Replaced whole per project on
every ETL run, as `MaterialNeed` is.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [erp_id](attributes/erp_id.md) | - |
| [erp_wbs_id](attributes/erp_wbs_id.md) | - |
| [name](attributes/name.md) | - |
| [objects](attributes/objects.md) | - |
| [project](attributes/project.md) | - |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | - |
