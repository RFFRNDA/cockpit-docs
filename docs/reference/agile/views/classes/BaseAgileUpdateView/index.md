# BaseAgileUpdateView

Kelas dasar UpdateView generik modul Agile yang menampilkan form pembaruan model dan mengirim notifikasi assignee baru.

## Definition

- **Type:** Class
- **Namespace:** `agile.views`
- **Bases:** `UpdateView`

```python
class BaseAgileUpdateView
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [template_name](attributes/template_name.md) | Path template HTML agile/generic_form.html yang digunakan seluruh view pembaruan. |

## Methods

| Method | Description |
| :--- | :--- |
| [form_valid](methods/form_valid.md) | Menyimpan perubahan form lalu memanggil notify_new_assignee sebelum mengembalikan respons sukses. |
| [get_context_data](methods/get_context_data.md) | Menyertakan nama model dan nama rute daftar model terkait ke dalam konteks template. |
| [get_success_url](methods/get_success_url.md) | Menambahkan pesan sukses pembaruan lalu mengembalikan URL rute daftar model terkait. |
