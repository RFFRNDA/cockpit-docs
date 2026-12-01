# NationalGanttChartView

TemplateView yang menampilkan jadwal task seluruh proyek terkonsolidasi berdasarkan filter yang dipilih.

## Definition

- **Type:** Class
- **Namespace:** `national_consolidator.views`
- **Bases:** `TemplateView`

```python
class NationalGanttChartView
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [template_name](attributes/template_name.md) | Path template HTML national_consolidator/gantt.html untuk halaman Gantt chart. |

## Methods

| Method | Description |
| :--- | :--- |
| [get_context_data](methods/get_context_data.md) | Menyaring proyek terkonsolidasi, memuat TaskRegister terurut fase dan tanggal mulai, serta menghitung jumlah milestone. |
