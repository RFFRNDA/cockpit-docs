# Project

Model data utama proyek Marketing beserta kode, pelanggan, jadwal, nilai kontrak, tipe kapal, yard, dan chat Telegram.

## Definition

- **Type:** Class
- **Namespace:** `marketing.models`
- **Bases:** `ProjectYards`, `models.Model`

```python
class Project
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [code](attributes/code.md) | Kode unik identitas proyek Marketing. |
| [contract_value](attributes/contract_value.md) | Nilai kontrak proyek dalam bentuk desimal. |
| [created_at](attributes/created_at.md) | Waktu pembuatan data proyek secara otomatis. |
| [customer](attributes/customer.md) | Nama pelanggan atau pemilik proyek. |
| [end_date](attributes/end_date.md) | Tanggal rencana berakhirnya proyek. |
| [name](attributes/name.md) | Nama proyek Marketing. |
| [project_manager](attributes/project_manager.md) | Nama manajer proyek yang bertanggung jawab. |
| [remark](attributes/remark.md) | Catatan tambahan opsional mengenai proyek. |
| [ship_type](attributes/ship_type.md) | Relasi ForeignKey opsional ke tipe kapal (ShipType) proyek. |
| [start_date](attributes/start_date.md) | Tanggal rencana dimulainya proyek. |
| [status](attributes/status.md) | Teks status proyek Marketing. |
| [telegram_chat_id](attributes/telegram_chat_id.md) | ID chat Telegram khusus proyek untuk pengiriman notifikasi laporan AI. |
| [thumbnail](attributes/thumbnail.md) | Gambar thumbnail proyek yang divalidasi oleh validate_image. |
| [yards](attributes/yards.md) | Relasi ManyToMany ke lokasi galangan atau site (Yard) tempat proyek dikerjakan. |
