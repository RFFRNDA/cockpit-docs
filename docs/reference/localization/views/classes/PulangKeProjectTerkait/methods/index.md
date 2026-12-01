# Methods (PulangKeProjectTerkait)

| Method | Description |
| :--- | :--- |
| [get_context_data](get_context_data.md) | Menyertakan `cancel_url` dari `url_batal()` ke dalam konteks template form. |
| [get_success_url](get_success_url.md) | Mengarahkan ke URL `posted_next` jika ada, atau ke URL dashboard proyek terkait melalui `url_project()`. |
| [project_id_tujuan](project_id_tujuan.md) | Mengembalikan `self.object.project_id` dari objek yang sedang disimpan atau dihapus. |
| [url_batal](url_batal.md) | Tujuan tombol Batal, dikirim ke template lewat `cancel_url`. |
| [url_project](url_project.md) | Membentuk URL `localization:project_dashboard` bila `project_id` ada, atau fallback ke `localization:dashboard`. |
