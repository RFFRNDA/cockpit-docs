# BaseAgileDeleteView

Kelas dasar DeleteView generik modul Agile untuk konfirmasi dan penghapusan instance model.

## Definition

- **Type:** Class
- **Namespace:** `agile.views`
- **Bases:** `DeleteView`

```python
class BaseAgileDeleteView
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [template_name](attributes/template_name.md) | Path template HTML agile/generic_confirm_delete.html untuk konfirmasi penghapusan. |

## Methods

| Method | Description |
| :--- | :--- |
| [get_context_data](methods/get_context_data.md) | Menyertakan nama model dan nama rute daftar model terkait ke dalam konteks template. |
| [get_success_url](methods/get_success_url.md) | Menambahkan pesan sukses penghapusan lalu mengembalikan URL rute daftar model terkait. |
