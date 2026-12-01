# MilestoneProcessViewMixin

A process reaches its project through its milestone, and lands back with that milestone open.

## Definition

- **Type:** Class
- **Namespace:** `pinishi.views`
- **Bases:** `PulangKeProjectTerkait`

```python
class MilestoneProcessViewMixin
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [model](attributes/model.md) | Model target yang dikelola mixin ini, yaitu `MilestoneProcess`. |

## Methods

| Method | Description |
| :--- | :--- |
| [form_project_id](methods/form_project_id.md) | Mengambil `project_id` dari milestone pada `?milestone=` saat membuat proses baru, atau jatuh kembali ke implementasi induk. |
| [milestone_from_link](methods/milestone_from_link.md) | The milestone named by `?milestone=` on the Add link, or None. |
| [project_id_tujuan](methods/project_id_tujuan.md) | Mengembalikan `project_id` melalui `self.object.milestone`. |
| [tab_tujuan_aktif](methods/tab_tujuan_aktif.md) | Mengembalikan tab `'milestones&milestone=<id>'` ketika objek ada, atau `'milestones'`. |
