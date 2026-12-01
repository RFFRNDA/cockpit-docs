# PurchasingPlanUpdateView

View berbasis kelas untuk mengubah data batch `PurchasingPlan`.

## Definition

- **Type:** Class
- **Namespace:** `pinishi.views`
- **Bases:** `PulangKeProjectTerkait`, `UpdateView`

```python
class PurchasingPlanUpdateView
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [form_class](attributes/form_class.md) | Kelas form pembaruan rencana pengadaan (`PurchasingPlanForm`). |
| [model](attributes/model.md) | Model target yang diubah, yaitu `PurchasingPlan`. |
| [tab_tujuan](attributes/tab_tujuan.md) | Tab dashboard tujuan setelah penyimpanan ('materials'). |
| [template_name](attributes/template_name.md) | Template form generik ('pinishi/generic_form.html'). |

## Methods

| Method | Description |
| :--- | :--- |
| [get_context_data](methods/get_context_data.md) | Menambahkan judul halaman 'Ubah Purchasing Plan' serta script `js/pages/pinishi/purchasing_plan_form.js` ke konteks template. |
| [get_form_kwargs](methods/get_form_kwargs.md) | Menyertakan `project_id` hasil `form_project_id()` ke dalam kwargs form. |
