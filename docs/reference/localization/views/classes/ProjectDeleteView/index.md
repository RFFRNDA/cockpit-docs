# ProjectDeleteView

View berbasis kelas untuk menghapus `Project` di Localization.

## Definition

- **Type:** Class
- **Namespace:** `localization.views`
- **Bases:** `PulangKeProjectIni`, `DeleteView`

```python
class ProjectDeleteView
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [model](attributes/model.md) | Model target yang dihapus, yaitu `Project`. |
| [template_name](attributes/template_name.md) | Template konfirmasi hapus generik ('localization/generic_confirm_delete.html'). |

## Methods

| Method | Description |
| :--- | :--- |
| [get_success_url](methods/get_success_url.md) | Mengarahkan kembali ke `localization:dashboard` karena proyek tujuan baru saja dihapus. |
