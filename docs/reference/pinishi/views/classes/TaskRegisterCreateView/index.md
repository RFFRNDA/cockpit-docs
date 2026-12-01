# TaskRegisterCreateView

View berbasis kelas untuk menambahkan baris pekerjaan atau milestone (`TaskRegister`) baru.

## Definition

- **Type:** Class
- **Namespace:** `pinishi.views`
- **Bases:** `PulangKeProjectTerkait`, `CreateView`

```python
class TaskRegisterCreateView
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [form_class](attributes/form_class.md) | Kelas form pembuatan task register (`TaskRegisterCreateForm`). |
| [model](attributes/model.md) | Model target yang dibuat, yaitu `TaskRegister`. |
| [tab_tujuan](attributes/tab_tujuan.md) | Tab dashboard tujuan default untuk jadwal ('schedule'). |
| [template_name](attributes/template_name.md) | Template form generik ('pinishi/generic_form.html'). |

## Methods

| Method | Description |
| :--- | :--- |
| [adds_milestone](methods/adds_milestone.md) | Opened from the Milestones tab's Add button, which sends `?is_milestone=1`. |
| [get_context_data](methods/get_context_data.md) | Menambahkan judul halaman ('Tambah Milestone' atau 'Tambah Task Register') serta `extra_js` pengecekan nomor task ke konteks template. |
| [get_initial](methods/get_initial.md) | Menetapkan nilai awal `is_milestone=True` apabila dibuka dari tombol tambah milestone. |
| [get_success_url](methods/get_success_url.md) | Mengarahkan langsung ke milestone baru di tab Milestones bila dibuat dari tombol tambah milestone, atau mengikuti URL induk. |
| [tab_tujuan_aktif](methods/tab_tujuan_aktif.md) | Mengembalikan tab `'milestones&milestone=<id>'` untuk milestone baru, `'milestones'` saat menambah milestone, atau `tab_tujuan`. |
