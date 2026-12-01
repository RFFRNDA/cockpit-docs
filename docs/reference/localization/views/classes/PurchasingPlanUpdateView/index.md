# PurchasingPlanUpdateView

View berbasis kelas untuk mengubah data `PurchasingPlan`.

## Definition

- **Type:** Class
- **Namespace:** `localization.views`
- **Bases:** `PulangKeProjectTerkait`, `UpdateView`

```python
class PurchasingPlanUpdateView
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [form_class](attributes/form_class.md) | Kelas form pembaruan rencana pengadaan (`PurchasingPlanForm`). |
| [model](attributes/model.md) | Model target yang diubah, yaitu `PurchasingPlan`. |
| [template_name](attributes/template_name.md) | Template form generik ('pinishi/generic_form.html'). |

## Methods

| Method | Description |
| :--- | :--- |
| [get_context_data](methods/get_context_data.md) | Menambahkan judul halaman 'Ubah Purchasing Plan' ke konteks template. |
