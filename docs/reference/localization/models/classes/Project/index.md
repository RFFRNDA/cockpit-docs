# Project

Model proyek di aplikasi Localization termasuk atribut sinkronisasi IM4/ERP dan relasi klasifikasi kapal.

## Definition

- **Type:** Class
- **Namespace:** `localization.models`
- **Bases:** `ProjectYards`, `models.Model`

```python
class Project
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [classification](attributes/classification.md) | FK opsional ke `Classification` untuk badan klasifikasi kapal proyek. |
| [code](attributes/code.md) | Kode unik proyek. |
| [contract_value](attributes/contract_value.md) | Nilai kontrak proyek secara opsional. |
| [created_at](attributes/created_at.md) | Waktu pembuatan record proyek yang diisi otomatis saat dibuat. |
| [customer](attributes/customer.md) | Nama pelanggan atau pemesan proyek. |
| [dari_im4](attributes/dari_im4.md) | Benar kalau baris ini ditarik dari ERP, bukan diketik atau di-seed. |
| [end_date](attributes/end_date.md) | Tanggal rencana selesainya proyek secara opsional. |
| [erp_id](attributes/erp_id.md) | ID unik proyek di sistem ERP/IM4 (`project_project.id`) yang hanya diisi oleh proses ETL. |
| [erp_synced_at](attributes/erp_synced_at.md) | Waktu sinkronisasi terakhir data proyek dari ERP/IM4. |
| [erp_task_done](attributes/erp_task_done.md) | Jumlah tugas proyek yang selesai di ERP berdasarkan sinkronisasi ETL. |
| [erp_task_late](attributes/erp_task_late.md) | Jumlah tugas proyek yang terlambat di ERP berdasarkan sinkronisasi ETL. |
| [erp_task_total](attributes/erp_task_total.md) | Jumlah total tugas proyek di ERP berdasarkan sinkronisasi ETL. |
| [name](attributes/name.md) | Nama proyek. |
| [objects](attributes/objects.md) | Manajer queryset proyek menggunakan `GuardedQuerySet.as_manager()`. |
| [project_manager](attributes/project_manager.md) | Nama atau kode manajer proyek secara opsional. |
| [remark](attributes/remark.md) | Catatan manual pengguna pada proyek yang terpisah dari kolom sinkronisasi ERP. |
| [ship_type](attributes/ship_type.md) | FK opsional ke `ShipType` yang menunjukkan jenis kapal atau produk proyek. |
| [start_date](attributes/start_date.md) | Tanggal rencana dimulainya proyek secara opsional. |
| [status](attributes/status.md) | Status proyek dalam bentuk teks secara opsional. |
| [telegram_chat_id](attributes/telegram_chat_id.md) | Chat ID Telegram khusus untuk pengiriman notifikasi proyek ini. |
| [thumbnail](attributes/thumbnail.md) | Gambar thumbnail opsional proyek dengan validasi gambar. |
| [yards](attributes/yards.md) | Relasi `ManyToManyField` ke lokasi `Yard` tempat pengerjaan proyek. |
