# PurchasingPlanUpdateView

View CRUD berbasis UpdateView untuk memperbarui PurchasingPlan pada proyek Marketing.

## Definition

- **Type:** Class
- **Namespace:** `marketing.views`
- **Bases:** `PulangKeProjectTerkait`, `UpdateView`

```python
class PurchasingPlanUpdateView
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [form_class](attributes/form_class.md) | Menentukan form kelas PurchasingPlanForm untuk pembaruan rencana pengadaan. |
| [model](attributes/model.md) | Menentukan model PurchasingPlan untuk view pembaruan. |
| [template_name](attributes/template_name.md) | Menentukan template form 'marketing/generic_form.html'. |

## Methods

| Method | Description |
| :--- | :--- |
| [get_context_data](methods/get_context_data.md) | Menambahkan judul halaman 'Ubah Purchasing Plan' ke context template. |
