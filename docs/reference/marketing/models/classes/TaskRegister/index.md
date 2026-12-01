# TaskRegister

Model jadwal tugas dan milestone proyek Marketing beserta langkah flow pra-kontrak, PIC, tanggal rencana, dan tanggal aktual.

## Definition

- **Type:** Class
- **Namespace:** `marketing.models`
- **Bases:** `models.Model`

```python
class TaskRegister
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [actual_mulai](attributes/actual_mulai.md) | Tanggal aktual dimulainya tugas. |
| [actual_selesai](attributes/actual_selesai.md) | Tanggal aktual diselesaikannya tugas. |
| [durasi](attributes/durasi.md) | Properti yang menghitung selisih hari antara tanggal mulai dan selesai rencana, atau None jika salah satu kosong. |
| [flow_step](attributes/flow_step.md) | Kunci langkah flow pra-kontrak tempat tugas ini dikelompokkan. |
| [is_milestone](attributes/is_milestone.md) | Penanda boolean apakah tugas berstatus milestone. |
| [kuantitas](attributes/kuantitas.md) | Keterangan teks kuantitas pekerjaan pada tugas. |
| [mulai](attributes/mulai.md) | Tanggal rencana dimulainya tugas. |
| [phase](attributes/phase.md) | Kolom fase produksi warisan berdasarkan TaskPhase yang dipertahankan untuk kompatibilitas data lama. |
| [pic](attributes/pic.md) | Nama penanggung jawab (PIC) tugas. |
| [project](attributes/project.md) | Relasi opsional ke Project pemilik tugas. |
| [selesai](attributes/selesai.md) | Tanggal rencana selesainya tugas. |
| [status](attributes/status.md) | Dibaca dari tanggal aktual, jadi tidak ada kolom status yang bisa lupa diubah. |
| [status_label](attributes/status_label.md) | Properti yang memetakan status tugas ke label bahasa Indonesia ('Selesai', 'Berjalan', atau 'Belum'). |
| [tahapan](attributes/tahapan.md) | Nama atau deskripsi uraian tugas. |
| [task_no](attributes/task_no.md) | Nomor atau kode urut tugas dalam proyek. |
| [terlambat](attributes/terlambat.md) | Properti boolean yang bernilai True jika tanggal selesai rencana sudah lewat hari ini dan actual_selesai masih kosong. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Konfigurasi metadata TaskRegister yang menetapkan UniqueConstraint pada kombinasi (project, task_no). |
