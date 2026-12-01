# TaskRegisterUpdateView

View berbasis kelas untuk mengubah baris `TaskRegister`.

## Definition

- **Type:** Class
- **Namespace:** `localization.views`
- **Bases:** `PulangKeProjectTerkait`, `UpdateView`

```python
class TaskRegisterUpdateView
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [form_class](attributes/form_class.md) | Kelas form pembaruan task register (`TaskRegisterForm`). |
| [model](attributes/model.md) | Model target yang diubah, yaitu `TaskRegister`. |
| [template_name](attributes/template_name.md) | Template form generik ('localization/generic_form.html'). |

## Methods

| Method | Description |
| :--- | :--- |
| [get_context_data](methods/get_context_data.md) | Menambahkan judul halaman 'Ubah Task Register' ke konteks template. |
