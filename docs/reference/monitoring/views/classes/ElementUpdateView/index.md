# ElementUpdateView

View berbasis kelas untuk mengubah data `ShipElement`.

## Definition

- **Type:** Class
- **Namespace:** `monitoring.views`
- **Bases:** `UpdateView`

```python
class ElementUpdateView
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [form_class](attributes/form_class.md) | Kelas form penyuntingan elemen (`ShipElementForm`). |
| [model](attributes/model.md) | Model target yang diubah, yaitu `ShipElement`. |
| [success_url](attributes/success_url.md) | URL tujuan setelah pembaruan, yaitu `monitoring:dashboard`. |
| [template_name](attributes/template_name.md) | Template form elemen ('monitoring/element_form.html'). |
