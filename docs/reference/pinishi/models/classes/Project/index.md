# Project

Model proyek pembangunan atau pekerjaan kapal pada modul Pinishi.

## Definition

- **Type:** Class
- **Namespace:** `pinishi.models`
- **Bases:** `ProjectYards`, `models.Model`

```python
class Project
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [code](attributes/code.md) | Kode unik proyek, misalnya kode lambung atau kontrak. |
| [contract_value](attributes/contract_value.md) | Nilai kontrak proyek dalam satuan desimal secara opsional. |
| [created_at](attributes/created_at.md) | Waktu pembuatan record proyek yang diisi otomatis saat dibuat. |
| [customer](attributes/customer.md) | Nama pelanggan atau pemesan proyek. |
| [end_date](attributes/end_date.md) | Tanggal rencana berakhirnya proyek secara opsional. |
| [name](attributes/name.md) | Nama proyek atau kapal. |
| [progress](attributes/progress.md) | Persentase kemajuan keseluruhan proyek secara opsional. |
| [project_manager](attributes/project_manager.md) | Nama atau kode manajer proyek secara opsional. |
| [ship_type](attributes/ship_type.md) | FK opsional ke `ShipType` yang menunjukkan jenis kapal proyek. |
| [start_date](attributes/start_date.md) | Tanggal rencana dimulainya proyek secara opsional. |
| [status](attributes/status.md) | Status teks proyek secara opsional. |
| [telegram_chat_id](attributes/telegram_chat_id.md) | Chat ID Telegram khusus untuk pengiriman notifikasi proyek ini. |
| [thumbnail](attributes/thumbnail.md) | Gambar thumbnail opsional proyek yang diunggah ke `project_thumbnails/` dengan validasi gambar. |
| [yards](attributes/yards.md) | Relasi `ManyToManyField` ke daftar lokasi `Yard` tempat pengerjaan proyek berlangsung. |
