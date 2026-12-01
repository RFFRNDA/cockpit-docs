# Attributes (PurchasingActivityComment)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [activity](activity.md) | - | FK ke `PurchasingActivity` yang dikomentari. |
| [author](author.md) | - | FK opsional ke akun pengguna penulis komentar. |
| [comment](comment.md) | - | Isi teks komentar pada aktivitas pengadaan. |
| [created_at](created_at.md) | - | Waktu pembuatan komentar yang diisi otomatis saat baris dibuat. |
| [project_id](project_id.md) | - | Properti yang mengembalikan `project_id` melalui `activity` induknya. |
| [updated_at](updated_at.md) | - | Waktu pembaruan komentar terakhir yang diisi otomatis saat disimpan. |
