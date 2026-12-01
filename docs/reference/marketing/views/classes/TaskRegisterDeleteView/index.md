# TaskRegisterDeleteView

View CRUD berbasis DeleteView untuk menghapus TaskRegister dan kembali ke tab schedule proyek.

## Definition

- **Type:** Class
- **Namespace:** `marketing.views`
- **Bases:** `PulangKeProjectTerkait`, `DeleteView`

```python
class TaskRegisterDeleteView
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [model](attributes/model.md) | Menentukan model TaskRegister untuk view penghapusan. |
| [tab_tujuan](attributes/tab_tujuan.md) | Menetapkan tab tujuan redirect sesudah hapus ke 'schedule'. |
| [template_name](attributes/template_name.md) | Menentukan template konfirmasi penghapusan 'marketing/generic_confirm_delete.html'. |
