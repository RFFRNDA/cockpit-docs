# Attributes (Project)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [classification](classification.md) | - | FK opsional ke `Classification` untuk badan klasifikasi kapal proyek. |
| [code](code.md) | - | Kode unik proyek. |
| [contract_value](contract_value.md) | - | Nilai kontrak proyek secara opsional. |
| [created_at](created_at.md) | - | Waktu pembuatan record proyek yang diisi otomatis saat dibuat. |
| [customer](customer.md) | - | Nama pelanggan atau pemesan proyek. |
| [dari_im4](dari_im4.md) | - | Benar kalau baris ini ditarik dari ERP, bukan diketik atau di-seed. |
| [end_date](end_date.md) | - | Tanggal rencana selesainya proyek secara opsional. |
| [erp_id](erp_id.md) | - | ID unik proyek di sistem ERP/IM4 (`project_project.id`) yang hanya diisi oleh proses ETL. |
| [erp_synced_at](erp_synced_at.md) | - | Waktu sinkronisasi terakhir data proyek dari ERP/IM4. |
| [erp_task_done](erp_task_done.md) | - | Jumlah tugas proyek yang selesai di ERP berdasarkan sinkronisasi ETL. |
| [erp_task_late](erp_task_late.md) | - | Jumlah tugas proyek yang terlambat di ERP berdasarkan sinkronisasi ETL. |
| [erp_task_total](erp_task_total.md) | - | Jumlah total tugas proyek di ERP berdasarkan sinkronisasi ETL. |
| [name](name.md) | - | Nama proyek. |
| [objects](objects.md) | - | Manajer queryset proyek menggunakan `GuardedQuerySet.as_manager()`. |
| [project_manager](project_manager.md) | - | Nama atau kode manajer proyek secara opsional. |
| [remark](remark.md) | - | Catatan manual pengguna pada proyek yang terpisah dari kolom sinkronisasi ERP. |
| [ship_type](ship_type.md) | - | FK opsional ke `ShipType` yang menunjukkan jenis kapal atau produk proyek. |
| [start_date](start_date.md) | - | Tanggal rencana dimulainya proyek secara opsional. |
| [status](status.md) | - | Status proyek dalam bentuk teks secara opsional. |
| [telegram_chat_id](telegram_chat_id.md) | - | Chat ID Telegram khusus untuk pengiriman notifikasi proyek ini. |
| [thumbnail](thumbnail.md) | - | Gambar thumbnail opsional proyek dengan validasi gambar. |
| [yards](yards.md) | - | Relasi `ManyToManyField` ke lokasi `Yard` tempat pengerjaan proyek. |
