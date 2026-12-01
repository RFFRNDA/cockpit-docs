# ProcessStageUpdateView

UpdateView untuk memperbarui status dan catatan satu ProcessStage.

## Definition

- **Type:** Class
- **Namespace:** `ceo_direction.views`
- **Bases:** `UpdateView`

```python
class ProcessStageUpdateView
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [fields](attributes/fields.md) | Daftar field model yang ditampilkan pada form yaitu status dan notes. |
| [model](attributes/model.md) | Model ProcessStage yang diperbarui oleh view ini. |
| [template_name](attributes/template_name.md) | Path template HTML ceo_direction/stage_form.html untuk form pembaruan tahapan. |

## Methods

| Method | Description |
| :--- | :--- |
| [form_valid](methods/form_valid.md) | Mengisi atau mengosongkan completed_date sesuai status Completed sebelum menyimpan form. |
| [get_success_url](methods/get_success_url.md) | Mengembalikan URL halaman detail elemen induk setelah tahapan berhasil disimpan. |
