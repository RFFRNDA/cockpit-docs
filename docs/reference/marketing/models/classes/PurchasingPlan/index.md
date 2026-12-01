# PurchasingPlan

Model rencana pengadaan material proyek Marketing beserta urutan, tanggal mulai pengadaan, lead time, target, dan statusnya.

## Definition

- **Type:** Class
- **Namespace:** `marketing.models`
- **Bases:** `models.Model`

```python
class PurchasingPlan
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [lead_time](attributes/lead_time.md) | Keterangan teks estimasi waktu tunggu pengadaan material. |
| [material](attributes/material.md) | Nama atau deskripsi material yang direncanakan untuk dibeli. |
| [procurement_start](attributes/procurement_start.md) | Tanggal rencana dimulainya proses pengadaan material. |
| [project](attributes/project.md) | Relasi opsional ke Project pemilik rencana pengadaan. |
| [seq](attributes/seq.md) | Nomor urut rencana pengadaan dalam proyek. |
| [sequence_used_target_date](attributes/sequence_used_target_date.md) | Tanggal target kebutuhan material pada tahapan proyek. |
| [sequence_used_target_event](attributes/sequence_used_target_event.md) | Nama peristiwa atau kegiatan target penggunaan material. |
| [STARTING_STATUS](attributes/STARTING_STATUS.md) | Konstanta status awal ('Not Started') yang ditetapkan saat rencana pengadaan dibuat. |
| [status](attributes/status.md) | Teks status tahapan pengadaan material. |
