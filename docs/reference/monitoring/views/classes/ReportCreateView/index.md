# ReportCreateView

View berbasis kelas untuk menambahkan `ProgressReport` baru dan memperbarui persentase progres elemen terkait.

## Definition

- **Type:** Class
- **Namespace:** `monitoring.views`
- **Bases:** `CreateView`

```python
class ReportCreateView
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [fields](attributes/fields.md) | Daftar field form yang diisi, yaitu `['progress_increment', 'notes']`. |
| [model](attributes/model.md) | Model target yang dibuat, yaitu `ProgressReport`. |
| [template_name](attributes/template_name.md) | Template form laporan progres ('monitoring/report_form.html'). |

## Methods

| Method | Description |
| :--- | :--- |
| [form_valid](methods/form_valid.md) | Menghitung progres baru elemen dalam rentang 0-100, menyimpan ke `ShipElement.progress`, dan mencatat `current_progress` pada laporan. |
| [get_context_data](methods/get_context_data.md) | Menyertakan objek `ShipElement` target sebagai 'element' ke dalam konteks template. |
| [get_success_url](methods/get_success_url.md) | Mengarahkan kembali ke halaman detail elemen terkait (`monitoring:element_detail`). |
