# PurchasingPlan

Model rencana pengadaan material proyek di aplikasi Localization.

## Definition

- **Type:** Class
- **Namespace:** `localization.models`
- **Bases:** `models.Model`

```python
class PurchasingPlan
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [lead_time](attributes/lead_time.md) | Teks keterangan lead time pengadaan material. |
| [material](attributes/material.md) | Nama material yang direncanakan pengadaannya. |
| [procurement_start](attributes/procurement_start.md) | Tanggal dimulainya proses pengadaan. |
| [project](attributes/project.md) | FK opsional ke `Project` pemilik rencana pengadaan. |
| [seq](attributes/seq.md) | Nomor urut rencana pengadaan dalam proyek. |
| [sequence_used_target_date](attributes/sequence_used_target_date.md) | Tanggal target material dibutuhkan oleh tahapan pekerjaan. |
| [sequence_used_target_event](attributes/sequence_used_target_event.md) | Nama pekerjaan atau kejadian yang membutuhkan material tersebut. |
| [STARTING_STATUS](attributes/STARTING_STATUS.md) | Nilai status awal ('Not Started') yang ditetapkan view saat membuat rencana pengadaan baru. |
| [status](attributes/status.md) | Status teks bebas progres rencana pengadaan, misalnya 'In Progress' atau 'Preparing Tender'. |
