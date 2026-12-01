# Attributes (TaskRegister)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [actual_mulai](actual_mulai.md) | - | Tanggal aktual dimulainya tugas. |
| [actual_selesai](actual_selesai.md) | - | Tanggal aktual diselesaikannya tugas. |
| [durasi](durasi.md) | - | Properti yang menghitung selisih hari antara tanggal mulai dan selesai rencana, atau None jika salah satu kosong. |
| [flow_step](flow_step.md) | - | Kunci langkah flow pra-kontrak tempat tugas ini dikelompokkan. |
| [is_milestone](is_milestone.md) | - | Penanda boolean apakah tugas berstatus milestone. |
| [kuantitas](kuantitas.md) | - | Keterangan teks kuantitas pekerjaan pada tugas. |
| [mulai](mulai.md) | - | Tanggal rencana dimulainya tugas. |
| [phase](phase.md) | - | Kolom fase produksi warisan berdasarkan TaskPhase yang dipertahankan untuk kompatibilitas data lama. |
| [pic](pic.md) | - | Nama penanggung jawab (PIC) tugas. |
| [project](project.md) | - | Relasi opsional ke Project pemilik tugas. |
| [selesai](selesai.md) | - | Tanggal rencana selesainya tugas. |
| [status](status.md) | - | Dibaca dari tanggal aktual, jadi tidak ada kolom status yang bisa lupa diubah. |
| [status_label](status_label.md) | - | Properti yang memetakan status tugas ke label bahasa Indonesia ('Selesai', 'Berjalan', atau 'Belum'). |
| [tahapan](tahapan.md) | - | Nama atau deskripsi uraian tugas. |
| [task_no](task_no.md) | - | Nomor atau kode urut tugas dalam proyek. |
| [terlambat](terlambat.md) | - | Properti boolean yang bernilai True jika tanggal selesai rencana sudah lewat hari ini dan actual_selesai masih kosong. |
