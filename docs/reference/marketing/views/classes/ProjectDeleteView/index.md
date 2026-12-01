# ProjectDeleteView

View CRUD berbasis DeleteView untuk menghapus Project dan kembali ke halaman dashboard modul Marketing.

## Definition

- **Type:** Class
- **Namespace:** `marketing.views`
- **Bases:** `PulangKeProjectIni`, `DeleteView`

```python
class ProjectDeleteView
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [model](attributes/model.md) | Menentukan model Project untuk view penghapusan. |
| [template_name](attributes/template_name.md) | Menentukan template konfirmasi penghapusan 'marketing/generic_confirm_delete.html'. |

## Methods

| Method | Description |
| :--- | :--- |
| [get_success_url](methods/get_success_url.md) | Mengembalikan URL halaman utama dashboard Marketing karena proyek tujuannya telah dihapus. |
