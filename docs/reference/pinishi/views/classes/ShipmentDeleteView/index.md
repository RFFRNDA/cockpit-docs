# ShipmentDeleteView

View berbasis kelas untuk menghapus data pengiriman (`Shipment`).

## Definition

- **Type:** Class
- **Namespace:** `pinishi.views`
- **Bases:** `PulangKeProjectTerkait`, `DeleteView`

```python
class ShipmentDeleteView
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [model](attributes/model.md) | Model target yang dihapus, yaitu `Shipment`. |
| [tab_tujuan](attributes/tab_tujuan.md) | Tab dashboard tujuan setelah penghapusan ('materials'). |
| [template_name](attributes/template_name.md) | Template konfirmasi hapus generik ('pinishi/generic_confirm_delete.html'). |
