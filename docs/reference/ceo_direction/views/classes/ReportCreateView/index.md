# ReportCreateView

CreateView untuk menambahkan ProgressReport baru pada satu StrategicDirection.

## Definition

- **Type:** Class
- **Namespace:** `ceo_direction.views`
- **Bases:** `CreateView`

```python
class ReportCreateView
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [fields](attributes/fields.md) | Daftar field model yang ditampilkan pada form yaitu progress_increment dan notes. |
| [model](attributes/model.md) | Model ProgressReport yang dibuat oleh view ini. |
| [template_name](attributes/template_name.md) | Path template HTML ceo_direction/report_form.html untuk form laporan progres. |

## Methods

| Method | Description |
| :--- | :--- |
| [form_valid](methods/form_valid.md) | Mengambil StrategicDirection berdasarkan pk di URL lalu menyimpan laporan melalui file_report dan mengalihkan ke URL sukses. |
| [get_context_data](methods/get_context_data.md) | Menambahkan objek element StrategicDirection terkait ke konteks template. |
| [get_success_url](methods/get_success_url.md) | Mengembalikan URL halaman detail elemen induk setelah laporan berhasil disimpan. |
