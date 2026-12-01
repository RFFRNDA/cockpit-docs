# ElementDetailView

View detail `ShipElement` yang menampilkan tahapan lifecycle dan riwayat laporan progresnya.

## Definition

- **Type:** Class
- **Namespace:** `monitoring.views`
- **Bases:** `DetailView`

```python
class ElementDetailView
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [context_object_name](attributes/context_object_name.md) | Nama variabel konteks template untuk objek elemen ('element'). |
| [model](attributes/model.md) | Model target yang ditampilkan, yaitu `ShipElement`. |
| [template_name](attributes/template_name.md) | Template halaman detail elemen ('monitoring/element_detail.html'). |

## Methods

| Method | Description |
| :--- | :--- |
| [get_context_data](methods/get_context_data.md) | Menginisialisasi lifecycle elemen lalu menyertakan `stages` dan `reports` ke dalam konteks template. |
