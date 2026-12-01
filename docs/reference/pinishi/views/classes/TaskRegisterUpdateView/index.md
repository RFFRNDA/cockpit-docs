# TaskRegisterUpdateView

View berbasis kelas untuk mengubah baris `TaskRegister`.

## Definition

- **Type:** Class
- **Namespace:** `pinishi.views`
- **Bases:** `PulangKeProjectTerkait`, `UpdateView`

```python
class TaskRegisterUpdateView
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [form_class](attributes/form_class.md) | Kelas form pembaruan task register (`TaskRegisterForm`). |
| [model](attributes/model.md) | Model target yang diubah, yaitu `TaskRegister`. |
| [tab_tujuan](attributes/tab_tujuan.md) | Tab dashboard tujuan setelah penyimpanan ('schedule'). |
| [template_name](attributes/template_name.md) | Template form generik ('pinishi/generic_form.html'). |

## Methods

| Method | Description |
| :--- | :--- |
| [get_context_data](methods/get_context_data.md) | Menambahkan judul halaman 'Ubah Task Register' serta `extra_js` ke konteks template. |
