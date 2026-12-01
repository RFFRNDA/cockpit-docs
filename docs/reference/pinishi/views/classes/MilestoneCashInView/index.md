# MilestoneCashInView

Cash-in plan and actual of one milestone; the first save creates its row.

## Definition

- **Type:** Class
- **Namespace:** `pinishi.views`
- **Bases:** `PulangKeProjectTerkait`, `UpdateView`

```python
class MilestoneCashInView
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [form_class](attributes/form_class.md) | Kelas form cash-in milestone (`MilestoneCashInForm`). |
| [model](attributes/model.md) | Model target yang dikelola, yaitu `MilestoneCashIn`. |
| [template_name](attributes/template_name.md) | Template form generik ('pinishi/generic_form.html'). |

## Methods

| Method | Description |
| :--- | :--- |
| [get_context_data](methods/get_context_data.md) | Menambahkan judul berisi nama milestone dan script `js/shared/nominal-input.js` ke konteks template. |
| [get_object](methods/get_object.md) | Mengambil baris `MilestoneCashIn` yang sudah ada untuk milestone terkait atau membuat instance baru di memori bila belum ada. |
| [project_id_tujuan](methods/project_id_tujuan.md) | Mengembalikan `project_id` milik milestone yang sedang dikelola cash-in-nya. |
| [tab_tujuan_aktif](methods/tab_tujuan_aktif.md) | Mengembalikan string parameter tab `'milestones&milestone=<id>'` agar halaman kembali membuka milestone tersebut. |
