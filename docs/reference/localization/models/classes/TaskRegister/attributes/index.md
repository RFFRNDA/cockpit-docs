# Attributes (TaskRegister)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [actual_mulai](actual_mulai.md) | - | Tanggal aktual tugas mulai dikerjakan. |
| [actual_selesai](actual_selesai.md) | - | Tanggal aktual tugas selesai dikerjakan. |
| [catatan](catatan.md) | - | Catatan manual pengguna pada baris tugas yang tidak ditimpa oleh sinkronisasi IM4. |
| [dari_im4](dari_im4.md) | - | Properti boolean yang bernilai benar jika tugas ini disinkronkan dari ERP (`erp_id` tidak kosong). |
| [durasi](durasi.md) | - | Properti yang menghitung selisih hari antara `mulai` dan `selesai`, atau None bila salah satunya kosong. |
| [erp_id](erp_id.md) | - | ID unik tugas di ERP (`project_task.id`) yang hanya diisi oleh sinkronisasi ETL IM4. |
| [erp_progress](erp_progress.md) | - | Persentase progres tugas versi ERP yang hanya diisi oleh sinkronisasi ETL IM4. |
| [erp_sequence](erp_sequence.md) | - | Urutan tugas versi ERP yang hanya diisi oleh sinkronisasi ETL IM4. |
| [is_milestone](is_milestone.md) | - | Penanda boolean apakah baris jadwal ini merupakan milestone. |
| [mulai](mulai.md) | - | Tanggal rencana dimulainya tugas. |
| [objects](objects.md) | - | Manajer queryset tugas menggunakan `GuardedQuerySet.as_manager()`. |
| [phase](phase.md) | - | Fase tugas berdasarkan pilihan `TaskPhase`. |
| [pic](pic.md) | - | Penanggung jawab pelaksanaan tugas. |
| [project](project.md) | - | FK opsional ke `Project` pemilik baris tugas. |
| [selesai](selesai.md) | - | Tanggal target selesainya tugas secara opsional. |
| [tahapan](tahapan.md) | - | Nama atau deskripsi tahapan tugas. |
| [task_no](task_no.md) | - | Nomor identifikasi tugas dalam proyek, misalnya 'M1' atau '1.1'. |
