# Attributes (WorkGroup)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [erp_id](erp_id.md) | - | ID unik baris `shipyard_project_material_progress` pada database ERP. |
| [erp_wbs_id](erp_wbs_id.md) | - | ID simpul WBS di ERP tempat work group ini berada. |
| [name](name.md) | - | Nama work group sebagaimana tertulis pada Material Progress ERP. |
| [objects](objects.md) | - | Manager model berbasis `GuardedQuerySet` untuk kueri `WorkGroup`. |
| [project](project.md) | - | Relasi ForeignKey ke `pinishi.Project` pemilik work group. |
