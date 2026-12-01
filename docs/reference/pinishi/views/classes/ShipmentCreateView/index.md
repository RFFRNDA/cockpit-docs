# ShipmentCreateView

View berbasis kelas untuk menambahkan pengiriman baru (`Shipment`) pada suatu batch material.

## Definition

- **Type:** Class
- **Namespace:** `pinishi.views`
- **Bases:** `PulangKeProjectTerkait`, `CreateView`

```python
class ShipmentCreateView
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [form_class](attributes/form_class.md) | Kelas form pembuatan pengiriman (`ShipmentCreateForm`). |
| [model](attributes/model.md) | Model target yang dibuat, yaitu `Shipment`. |
| [tab_tujuan](attributes/tab_tujuan.md) | Tab dashboard tujuan setelah penyimpanan ('materials'). |
| [template_name](attributes/template_name.md) | Template form generik ('pinishi/generic_form.html'). |

## Methods

| Method | Description |
| :--- | :--- |
| [get_context_data](methods/get_context_data.md) | Menambahkan judul halaman 'Tambah Pengiriman' ke konteks template. |
| [get_initial](methods/get_initial.md) | Batch dan nomor urutnya diisikan dari baris tempat tombolnya ditekan. |
