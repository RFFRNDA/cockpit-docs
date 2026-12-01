# MilestoneProcessCreateView

View berbasis kelas untuk menambahkan langkah `MilestoneProcess` baru pada suatu milestone.

## Definition

- **Type:** Class
- **Namespace:** `pinishi.views`
- **Bases:** `MilestoneProcessViewMixin`, `CreateView`

```python
class MilestoneProcessCreateView
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [form_class](attributes/form_class.md) | Kelas form pembuatan proses milestone (`MilestoneProcessCreateForm`). |
| [template_name](attributes/template_name.md) | Template form generik ('pinishi/generic_form.html'). |

## Methods

| Method | Description |
| :--- | :--- |
| [get_context_data](methods/get_context_data.md) | Menambahkan judul halaman 'Tambah Process Milestone' ke konteks template. |
| [get_form_kwargs](methods/get_form_kwargs.md) | Menyertakan `project_id` hasil `form_project_id()` ke dalam kwargs form. |
| [get_initial](methods/get_initial.md) | Mengisi nilai awal `milestone` dan urutan `seq` berikutnya dari parameter `?milestone=`. |
