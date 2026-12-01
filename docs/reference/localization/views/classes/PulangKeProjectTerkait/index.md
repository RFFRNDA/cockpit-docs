# PulangKeProjectTerkait

`success_url` yang menyebut project dari objek yang barusan disimpan.

## Definition

- **Type:** Class
- **Namespace:** `localization.views`

```python
class PulangKeProjectTerkait
```

## Remarks

Route `localization:dashboard` tidak menyebut project, dan `dashboard()` di
atas mengisi yang tidak disebut itu sendiri dengan `Project.objects.first()`
-- baris pertama menurut urutan default database, yang tidak ada
hubungannya dengan apa yang barusan disimpan. Sebagai pintu masuk modul
jawaban itu masuk akal; sebagai tujuan sesudah simpan tidak, karena di situ
project-nya justru sudah diketahui. Selama dipakai begitu, tiap penyimpanan
memindahkan pengguna ke project lain tanpa mengatakannya -- yang muncul
dashboard yang sah dan lengkap, cuma milik project lain. Duduk perkaranya
di heruwibo/pal-monitor#61.

Project tujuannya dibaca dari `self.object`, bukan dari `?project_id=`
kiriman pemanggil: tidak semua tautan mengirimnya (`task_create` dan`plan_create` di dashboard tidak), dan yang mengirimnya bisa menunjuk
project lain daripada yang akhirnya dipilih di dalam form.

Berlaku juga untuk `DeleteView`: `get_success_url()` dipanggil **sebelum**`self.object.delete()`, dan yang dibaca `project_id` -- kolom yang sudah ada
di objeknya, jadi tidak ada query yang berangkat ke baris yang sebentar lagi
hilang.

Seluruh FK `project` di modul ini `null=True`. Objek tanpa project tetap
butuh tujuan, dan di situ `localization:dashboard` justru jawaban yang benar
-- memang tidak ada project yang bisa disebut.

## Methods

| Method | Description |
| :--- | :--- |
| [get_context_data](methods/get_context_data.md) | Menyertakan `cancel_url` dari `url_batal()` ke dalam konteks template form. |
| [get_success_url](methods/get_success_url.md) | Mengarahkan ke URL `posted_next` jika ada, atau ke URL dashboard proyek terkait melalui `url_project()`. |
| [project_id_tujuan](methods/project_id_tujuan.md) | Mengembalikan `self.object.project_id` dari objek yang sedang disimpan atau dihapus. |
| [url_batal](methods/url_batal.md) | Tujuan tombol Batal, dikirim ke template lewat `cancel_url`. |
| [url_project](methods/url_project.md) | Membentuk URL `localization:project_dashboard` bila `project_id` ada, atau fallback ke `localization:dashboard`. |
