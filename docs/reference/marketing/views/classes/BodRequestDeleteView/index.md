# BodRequestDeleteView

View CRUD berbasis DeleteView untuk menghapus BodRequest dan kembali ke tab approvals proyek.

## Definition

- **Type:** Class
- **Namespace:** `marketing.views`
- **Bases:** `PulangKeProjectTerkait`, `DeleteView`

```python
class BodRequestDeleteView
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [model](attributes/model.md) | Menentukan model BodRequest untuk view penghapusan. |
| [tab_tujuan](attributes/tab_tujuan.md) | Menetapkan tab tujuan redirect sesudah hapus ke 'approvals'. |
| [template_name](attributes/template_name.md) | Menentukan template konfirmasi penghapusan 'marketing/generic_confirm_delete.html'. |
