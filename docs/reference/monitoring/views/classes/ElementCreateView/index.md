# ElementCreateView

View berbasis kelas untuk membuat data `ShipElement` baru.

## Definition

- **Type:** Class
- **Namespace:** `monitoring.views`
- **Bases:** `CreateView`

```python
class ElementCreateView
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [form_class](attributes/form_class.md) | Kelas form pendaftaran elemen (`ShipElementCreateForm`). |
| [model](attributes/model.md) | Model target yang dibuat, yaitu `ShipElement`. |
| [success_url](attributes/success_url.md) | URL tujuan setelah penyimpanan, yaitu `monitoring:dashboard`. |
| [template_name](attributes/template_name.md) | Template form elemen ('monitoring/element_form.html'). |
