# Attributes (Project)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [code](code.md) | - | Kode unik proyek, misalnya kode lambung atau kontrak. |
| [contract_value](contract_value.md) | - | Nilai kontrak proyek dalam satuan desimal secara opsional. |
| [created_at](created_at.md) | - | Waktu pembuatan record proyek yang diisi otomatis saat dibuat. |
| [customer](customer.md) | - | Nama pelanggan atau pemesan proyek. |
| [end_date](end_date.md) | - | Tanggal rencana berakhirnya proyek secara opsional. |
| [name](name.md) | - | Nama proyek atau kapal. |
| [progress](progress.md) | - | Persentase kemajuan keseluruhan proyek secara opsional. |
| [project_manager](project_manager.md) | - | Nama atau kode manajer proyek secara opsional. |
| [ship_type](ship_type.md) | - | FK opsional ke `ShipType` yang menunjukkan jenis kapal proyek. |
| [start_date](start_date.md) | - | Tanggal rencana dimulainya proyek secara opsional. |
| [status](status.md) | - | Status teks proyek secara opsional. |
| [telegram_chat_id](telegram_chat_id.md) | - | Chat ID Telegram khusus untuk pengiriman notifikasi proyek ini. |
| [thumbnail](thumbnail.md) | - | Gambar thumbnail opsional proyek yang diunggah ke `project_thumbnails/` dengan validasi gambar. |
| [yards](yards.md) | - | Relasi `ManyToManyField` ke daftar lokasi `Yard` tempat pengerjaan proyek berlangsung. |
