# TaskRegisterCreateView

View berbasis kelas untuk membuat baris `TaskRegister` baru di Localization.

## Definition

- **Type:** Class
- **Namespace:** `localization.views`
- **Bases:** `PulangKeProjectTerkait`, `CreateView`

```python
class TaskRegisterCreateView
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [form_class](attributes/form_class.md) | Kelas form pembuatan task register (`TaskRegisterCreateForm`). |
| [model](attributes/model.md) | Model target yang dibuat, yaitu `TaskRegister`. |
| [template_name](attributes/template_name.md) | Template form generik ('localization/generic_form.html'). |

## Methods

| Method | Description |
| :--- | :--- |
| [get_context_data](methods/get_context_data.md) | Menambahkan judul halaman ('Tambah Milestone' atau 'Tambah Task Register') ke konteks template. |
