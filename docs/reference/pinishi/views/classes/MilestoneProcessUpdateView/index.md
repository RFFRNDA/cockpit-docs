# MilestoneProcessUpdateView

View berbasis kelas untuk mengubah langkah `MilestoneProcess`.

## Definition

- **Type:** Class
- **Namespace:** `pinishi.views`
- **Bases:** `MilestoneProcessViewMixin`, `UpdateView`

```python
class MilestoneProcessUpdateView
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [form_class](attributes/form_class.md) | Kelas form pembaruan proses milestone (`MilestoneProcessForm`). |
| [template_name](attributes/template_name.md) | Template form generik ('pinishi/generic_form.html'). |

## Methods

| Method | Description |
| :--- | :--- |
| [get_context_data](methods/get_context_data.md) | Menambahkan judul halaman 'Ubah Process Milestone' ke konteks template. |
| [get_form_kwargs](methods/get_form_kwargs.md) | Menyertakan `project_id` hasil `form_project_id()` ke dalam kwargs form. |
