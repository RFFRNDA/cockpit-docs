# ObstacleCommentDeleteView

View berbasis kelas untuk menghapus `ObstacleComment` dengan pembatasan akses `AuthorOrModerator`.

## Definition

- **Type:** Class
- **Namespace:** `pinishi.views`
- **Bases:** `AuthorOrModerator`, `PulangKeProjectTerkait`, `DeleteView`

```python
class ObstacleCommentDeleteView
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [model](attributes/model.md) | Model target yang dihapus, yaitu `ObstacleComment`. |
| [tab_tujuan](attributes/tab_tujuan.md) | Tab dashboard tujuan setelah penghapusan ('issues'). |
| [template_name](attributes/template_name.md) | Template konfirmasi hapus generik ('pinishi/generic_confirm_delete.html'). |
