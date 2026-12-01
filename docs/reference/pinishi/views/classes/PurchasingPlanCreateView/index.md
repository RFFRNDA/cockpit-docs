# PurchasingPlanCreateView

View berbasis kelas untuk menambahkan batch rencana pengadaan material (`PurchasingPlan`) baru.

## Definition

- **Type:** Class
- **Namespace:** `pinishi.views`
- **Bases:** `PulangKeProjectTerkait`, `CreateView`

```python
class PurchasingPlanCreateView
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [form_class](attributes/form_class.md) | Kelas form pembuatan rencana pengadaan (`PurchasingPlanCreateForm`). |
| [model](attributes/model.md) | Model target yang dibuat, yaitu `PurchasingPlan`. |
| [tab_tujuan](attributes/tab_tujuan.md) | Tab dashboard tujuan setelah penyimpanan ('materials'). |
| [template_name](attributes/template_name.md) | Template form generik ('pinishi/generic_form.html'). |

## Methods

| Method | Description |
| :--- | :--- |
| [get_context_data](methods/get_context_data.md) | Menambahkan judul halaman 'Tambah Purchasing Plan' serta script `js/pages/pinishi/purchasing_plan_form.js` ke konteks template. |
| [get_form_kwargs](methods/get_form_kwargs.md) | Menyertakan `project_id` hasil `form_project_id()` ke dalam kwargs form. |
| [get_initial](methods/get_initial.md) | Mengisi nomor urut awal `seq` berikutnya berdasarkan nilai maksimum `seq` pada proyek terkait. |
