# BaseAgileCreateView

Kelas dasar CreateView generik modul Agile yang menampilkan form pembuatan model dan mengirim notifikasi assignee baru.

## Definition

- **Type:** Class
- **Namespace:** `agile.views`
- **Bases:** `CreateView`

```python
class BaseAgileCreateView
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [template_name](attributes/template_name.md) | Path template HTML agile/generic_form.html yang digunakan seluruh view pembuatan. |

## Methods

| Method | Description |
| :--- | :--- |
| [form_valid](methods/form_valid.md) | Menyimpan form lalu memanggil notify_new_assignee sebelum mengembalikan respons sukses. |
| [get_context_data](methods/get_context_data.md) | Menyertakan nama model dan nama rute daftar model terkait ke dalam konteks template. |
| [get_success_url](methods/get_success_url.md) | Menambahkan pesan sukses lalu mengembalikan URL rute daftar model terkait. |
