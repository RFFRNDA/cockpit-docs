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
| [erp_id](attributes/erp_id.md) | ID unik baris `shipyard_project_material_progress` pada database ERP. |
| [erp_wbs_id](attributes/erp_wbs_id.md) | ID simpul WBS di ERP tempat work group ini berada. |
| [name](attributes/name.md) | Nama work group sebagaimana tertulis pada Material Progress ERP. |
| [objects](attributes/objects.md) | Manager model berbasis `GuardedQuerySet` untuk kueri `WorkGroup`. |
| [project](attributes/project.md) | Relasi ForeignKey ke `pinishi.Project` pemilik work group. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | - |
