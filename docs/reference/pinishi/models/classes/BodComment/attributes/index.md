# Attributes (BodComment)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [author](author.md) | - | FK opsional ke akun pengguna penulis komentar BoD. |
| [bod_request](bod_request.md) | - | FK ke permintaan BoD (`BodRequest`) yang dikomentari. |
| [comment](comment.md) | - | Isi teks komentar dari BoD. |
| [created_at](created_at.md) | - | Waktu pembuatan komentar yang diisi otomatis saat baris dibuat. |
| [project_id](project_id.md) | - | Properti yang mengembalikan `project_id` dari `bod_request` induknya. |
| [updated_at](updated_at.md) | - | Waktu pembaruan komentar terakhir yang diisi otomatis saat baris disimpan. |
