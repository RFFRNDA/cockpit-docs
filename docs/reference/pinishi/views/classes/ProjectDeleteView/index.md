# ProjectDeleteView

View berbasis kelas untuk menghapus `Project` dengan perlindungan relasi terproteksi (`RefuseProtectedDeleteMixin`).

## Definition

- **Type:** Class
- **Namespace:** `pinishi.views`
- **Bases:** `RefuseProtectedDeleteMixin`, `PulangKeProjectIni`, `DeleteView`

```python
class ProjectDeleteView
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [model](attributes/model.md) | Model target yang dihapus, yaitu `Project`. |
| [template_name](attributes/template_name.md) | Template konfirmasi hapus generik ('pinishi/generic_confirm_delete.html'). |

## Methods

| Method | Description |
| :--- | :--- |
| [get_success_url](methods/get_success_url.md) | Mengarahkan kembali ke `pinishi:dashboard` karena proyek tujuan baru saja dihapus. |
