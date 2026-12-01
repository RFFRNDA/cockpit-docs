# Attributes (ObstacleComment)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [author](author.md) | - | FK opsional ke akun pengguna penulis komentar. |
| [channel](channel.md) | - | Kanal komentar (`TEAM` atau `BOD`) berdasarkan `ObstacleComment.Channel`. |
| [comment](comment.md) | - | Isi teks komentar pada isu. |
| [created_at](created_at.md) | - | Waktu pembuatan komentar yang diisi otomatis saat baris dibuat. |
| [obstacle](obstacle.md) | - | FK ke `Obstacle` yang dikomentari. |
| [project_id](project_id.md) | - | Properti yang mengembalikan `project_id` dari `obstacle` induknya. |
| [updated_at](updated_at.md) | - | Waktu pembaruan terakhir komentar yang diisi otomatis saat disimpan. |
