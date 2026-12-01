# Methods (PulangKeProjectTerkait)

| Method | Description |
| :--- | :--- |
| [form_project_id](form_project_id.md) | Project milik record yang sedang dikerjakan halaman ini. |
| [get_context_data](get_context_data.md) | Menyertakan `cancel_url` dan `return_to` tervalidasi ke dalam konteks template form. |
| [get_initial](get_initial.md) | Mengisi nilai awal field `project` dari query parameter `?project_id=` ketika membuat objek baru. |
| [get_success_url](get_success_url.md) | Menentukan URL tujuan setelah simpan atau hapus menuju halaman asal yang lolos `origin_page` atau tab proyek terkait. |
| [origin_candidate](origin_candidate.md) | Halaman asal kiriman klien, belum disaring. |
| [parent_project_id](parent_project_id.md) | Project of the parent record an Add link prefilled (`?purchasing_plan_id=`, ...). |
| [project_id_tujuan](project_id_tujuan.md) | Mengembalikan `self.object.project_id` dari objek yang disimpan atau dihapus. |
| [tab_tujuan_aktif](tab_tujuan_aktif.md) | Panel tujuan untuk objek ini. |
| [url_batal](url_batal.md) | Tujuan tombol Batal, dikirim ke template lewat `cancel_url`. |
| [url_project](url_project.md) | Membentuk URL dashboard proyek dengan query `?tab=` aktif atau fallback ke `pinishi:dashboard` bila `project_id` kosong. |
