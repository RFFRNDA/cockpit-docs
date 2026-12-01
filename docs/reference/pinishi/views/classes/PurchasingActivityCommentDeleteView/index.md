# PurchasingActivityCommentDeleteView

View berbasis kelas untuk menghapus `PurchasingActivityComment` dengan pembatasan akses `AuthorOrModerator`.

## Definition

- **Type:** Class
- **Namespace:** `pinishi.views`
- **Bases:** `AuthorOrModerator`, `PulangKeProjectTerkait`, `DeleteView`

```python
class PurchasingActivityCommentDeleteView
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [model](attributes/model.md) | Model target yang dihapus, yaitu `PurchasingActivityComment`. |
| [tab_tujuan](attributes/tab_tujuan.md) | Tab dashboard tujuan setelah penghapusan ('materials'). |
| [template_name](attributes/template_name.md) | Template konfirmasi hapus generik ('pinishi/generic_confirm_delete.html'). |
