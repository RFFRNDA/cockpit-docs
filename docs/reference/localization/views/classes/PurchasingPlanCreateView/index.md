# PurchasingPlanCreateView

View berbasis kelas untuk membuat rencana pengadaan (`PurchasingPlan`) baru di Localization.

## Definition

- **Type:** Class
- **Namespace:** `localization.views`
- **Bases:** `PulangKeProjectTerkait`, `CreateView`

```python
class PurchasingPlanCreateView
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [form_class](attributes/form_class.md) | Kelas form pembuatan rencana pengadaan (`PurchasingPlanCreateForm`). |
| [model](attributes/model.md) | Model target yang dibuat, yaitu `PurchasingPlan`. |
| [template_name](attributes/template_name.md) | Template form generik ('localization/generic_form.html'). |

## Methods

| Method | Description |
| :--- | :--- |
| [form_valid](methods/form_valid.md) | Mengisi `status` rencana baru dengan `PurchasingPlan.STARTING_STATUS` sebelum menyimpan form. |
| [get_context_data](methods/get_context_data.md) | Menambahkan judul halaman 'Tambah Purchasing Plan' ke konteks template. |
