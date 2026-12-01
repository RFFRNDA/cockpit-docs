# ProcessStageUpdateView

View berbasis kelas untuk memperbarui status dan catatan sebuah `ProcessStage`.

## Definition

- **Type:** Class
- **Namespace:** `monitoring.views`
- **Bases:** `UpdateView`

```python
class ProcessStageUpdateView
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [fields](attributes/fields.md) | Daftar field form yang diedit, yaitu `['status', 'notes']`. |
| [model](attributes/model.md) | Model target yang diubah, yaitu `ProcessStage`. |
| [template_name](attributes/template_name.md) | Template form tahap proses ('monitoring/stage_form.html'). |

## Methods

| Method | Description |
| :--- | :--- |
| [form_valid](methods/form_valid.md) | Mengisi `completed_date` dengan tanggal hari ini saat status menjadi 'Completed' atau mengosongkannya jika bukan 'Completed'. |
| [get_success_url](methods/get_success_url.md) | Mengarahkan kembali ke halaman detail `ShipElement` pemilik tahap (`monitoring:element_detail`). |
