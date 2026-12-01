# PurchasingPlanCreateView

View CRUD berbasis CreateView untuk menambahkan PurchasingPlan baru pada proyek Marketing.

## Definition

- **Type:** Class
- **Namespace:** `marketing.views`
- **Bases:** `PulangKeProjectTerkait`, `CreateView`

```python
class PurchasingPlanCreateView
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [form_class](attributes/form_class.md) | Menentukan form kelas PurchasingPlanCreateForm untuk pembuatan rencana pengadaan. |
| [model](attributes/model.md) | Menentukan model PurchasingPlan untuk view pembuatan. |
| [template_name](attributes/template_name.md) | Menentukan template form 'marketing/generic_form.html'. |

## Methods

| Method | Description |
| :--- | :--- |
| [form_valid](methods/form_valid.md) | Mengisi status awal objek dengan PurchasingPlan.STARTING_STATUS sebelum menyimpan form. |
| [get_context_data](methods/get_context_data.md) | Menambahkan judul halaman 'Tambah Purchasing Plan' ke context template. |
