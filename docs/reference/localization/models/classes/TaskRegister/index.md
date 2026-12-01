# TaskRegister

Model baris tugas atau milestone jadwal proyek di Localization beserta kolom sinkronisasi IM4/ERP.

## Definition

- **Type:** Class
- **Namespace:** `localization.models`
- **Bases:** `models.Model`

```python
class TaskRegister
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [actual_mulai](attributes/actual_mulai.md) | Tanggal aktual tugas mulai dikerjakan. |
| [actual_selesai](attributes/actual_selesai.md) | Tanggal aktual tugas selesai dikerjakan. |
| [catatan](attributes/catatan.md) | Catatan manual pengguna pada baris tugas yang tidak ditimpa oleh sinkronisasi IM4. |
| [dari_im4](attributes/dari_im4.md) | Properti boolean yang bernilai benar jika tugas ini disinkronkan dari ERP (`erp_id` tidak kosong). |
| [durasi](attributes/durasi.md) | Properti yang menghitung selisih hari antara `mulai` dan `selesai`, atau None bila salah satunya kosong. |
| [erp_id](attributes/erp_id.md) | ID unik tugas di ERP (`project_task.id`) yang hanya diisi oleh sinkronisasi ETL IM4. |
| [erp_progress](attributes/erp_progress.md) | Persentase progres tugas versi ERP yang hanya diisi oleh sinkronisasi ETL IM4. |
| [erp_sequence](attributes/erp_sequence.md) | Urutan tugas versi ERP yang hanya diisi oleh sinkronisasi ETL IM4. |
| [is_milestone](attributes/is_milestone.md) | Penanda boolean apakah baris jadwal ini merupakan milestone. |
| [mulai](attributes/mulai.md) | Tanggal rencana dimulainya tugas. |
| [objects](attributes/objects.md) | Manajer queryset tugas menggunakan `GuardedQuerySet.as_manager()`. |
| [phase](attributes/phase.md) | Fase tugas berdasarkan pilihan `TaskPhase`. |
| [pic](attributes/pic.md) | Penanggung jawab pelaksanaan tugas. |
| [project](attributes/project.md) | FK opsional ke `Project` pemilik baris tugas. |
| [selesai](attributes/selesai.md) | Tanggal target selesainya tugas secara opsional. |
| [tahapan](attributes/tahapan.md) | Nama atau deskripsi tahapan tugas. |
| [task_no](attributes/task_no.md) | Nomor identifikasi tugas dalam proyek, misalnya 'M1' atau '1.1'. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Konfigurasi `Meta` dengan `UniqueConstraint` untuk `(project, task_no)` dan `(project, erp_id)`. |
