# ElementDetailView

DetailView untuk menampilkan rincian satu StrategicDirection beserta tahapan proses dan laporan progresnya.

## Definition

- **Type:** Class
- **Namespace:** `ceo_direction.views`
- **Bases:** `DetailView`

```python
class ElementDetailView
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [context_object_name](attributes/context_object_name.md) | Nama variabel konteks 'element' untuk objek StrategicDirection di template. |
| [model](attributes/model.md) | Model StrategicDirection yang ditampilkan oleh view ini. |
| [template_name](attributes/template_name.md) | Path template HTML ceo_direction/element_detail.html untuk halaman detail elemen. |

## Methods

| Method | Description |
| :--- | :--- |
| [get_context_data](methods/get_context_data.md) | Menginisialisasi tahapan proses jika belum ada lalu menyertakan stages dan daftar reports terurut terbaru ke konteks. |
