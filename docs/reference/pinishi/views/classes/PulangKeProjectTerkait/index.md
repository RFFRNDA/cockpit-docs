# PulangKeProjectTerkait

`success_url` yang menyebut project dari objek yang barusan disimpan.

## Definition

- **Type:** Class
- **Namespace:** `pinishi.views`

```python
class PulangKeProjectTerkait
```

## Remarks

Route `pinishi:dashboard` tidak menyebut project, dan `dashboard()` di atas
mengisi yang tidak disebut itu sendiri lewat `Project.objects.first()` --
baris pertama menurut urutan default database, yang tidak ada hubungannya
dengan apa yang barusan disimpan. Sebagai pintu masuk modul jawaban itu
masuk akal; sebagai tujuan sesudah simpan tidak, karena di situ project-nya
justru sudah diketahui. Aturan lengkapnya di
md_files/design/13-tujuan-sesudah-simpan.md; bentuk yang sama di modul
localization duduk perkaranya di heruwibo/pal-monitor#61.

Project tujuannya dibaca dari `self.object`, bukan dari `?project_id=`
kiriman pemanggil: tidak semua tautan mengirimnya, dan yang mengirimnya bisa
menunjuk project lain daripada yang akhirnya dipilih di dalam form.
`DeleteView` ikut memakainya: `get_success_url()` dipanggil **sebelum**`self.object.delete()`, dan yang dibaca `project_id` -- kolom yang sudah ada
di objeknya, jadi tidak ada query yang berangkat ke baris yang sebentar lagi
hilang.

Seluruh FK `project` di modul ini `null=True`. Objek tanpa project tetap
butuh tujuan, dan di situ `pinishi:dashboard` justru jawaban yang benar --
memang tidak ada project yang bisa disebut.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [tab_tujuan](attributes/tab_tujuan.md) | - |

## Methods

| Method | Description |
| :--- | :--- |
| [form_project_id](methods/form_project_id.md) | Project milik record yang sedang dikerjakan halaman ini. |
| [get_context_data](methods/get_context_data.md) | - |
| [get_initial](methods/get_initial.md) | - |
| [get_success_url](methods/get_success_url.md) | - |
| [origin_candidate](methods/origin_candidate.md) | Halaman asal kiriman klien, belum disaring. |
| [parent_project_id](methods/parent_project_id.md) | Project of the parent record an Add link prefilled (`?purchasing_plan_id=`, ...). |
| [project_id_tujuan](methods/project_id_tujuan.md) | - |
| [tab_tujuan_aktif](methods/tab_tujuan_aktif.md) | Panel tujuan untuk objek ini. |
| [url_batal](methods/url_batal.md) | Tujuan tombol Batal, dikirim ke template lewat `cancel_url`. |
| [url_project](methods/url_project.md) | - |
