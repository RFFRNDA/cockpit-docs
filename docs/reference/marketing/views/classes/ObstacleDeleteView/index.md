# ObstacleDeleteView

View CRUD berbasis DeleteView untuk menghapus Obstacle dan kembali ke tab issues proyek.

## Definition

- **Type:** Class
- **Namespace:** `marketing.views`
- **Bases:** `PulangKeProjectTerkait`, `DeleteView`

```python
class ObstacleDeleteView
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [model](attributes/model.md) | Menentukan model Obstacle untuk view penghapusan. |
| [tab_tujuan](attributes/tab_tujuan.md) | Menetapkan tab tujuan redirect sesudah hapus ke 'issues'. |
| [template_name](attributes/template_name.md) | Menentukan template konfirmasi penghapusan 'marketing/generic_confirm_delete.html'. |
