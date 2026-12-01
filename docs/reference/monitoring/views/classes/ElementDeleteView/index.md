# ElementDeleteView

View berbasis kelas untuk menghapus `ShipElement`.

## Definition

- **Type:** Class
- **Namespace:** `monitoring.views`
- **Bases:** `DeleteView`

```python
class ElementDeleteView
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [model](attributes/model.md) | Model target yang dihapus, yaitu `ShipElement`. |
| [success_url](attributes/success_url.md) | URL tujuan setelah penghapusan, yaitu `monitoring:dashboard`. |
| [template_name](attributes/template_name.md) | Template konfirmasi hapus elemen ('monitoring/element_confirm_delete.html'). |
