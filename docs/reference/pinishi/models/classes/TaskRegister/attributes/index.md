# Attributes (TaskRegister)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [actual_mulai](actual_mulai.md) | - | Tanggal aktual pekerjaan mulai dikerjakan. |
| [actual_selesai](actual_selesai.md) | - | Tanggal aktual pekerjaan selesai dikerjakan. |
| [durasi](durasi.md) | - | Properti yang menghitung selisih hari antara `mulai` dan `selesai`, atau None bila salah satunya kosong. |
| [is_milestone](is_milestone.md) | - | Penanda boolean apakah baris jadwal ini merupakan milestone kunci proyek. |
| [kuantitas](kuantitas.md) | - | Keterangan kuantitas atau volume pekerjaan secara opsional. |
| [mulai](mulai.md) | - | Tanggal rencana dimulainya pekerjaan. |
| [phase](phase.md) | - | Fase proyek pekerjaan berdasarkan pilihan `TaskPhase`. |
| [pic](pic.md) | - | Nama orang atau divisi penanggung jawab pekerjaan. |
| [project](project.md) | - | FK opsional ke `Project` pemilik baris task register ini. |
| [selesai](selesai.md) | - | Tanggal target selesainya pekerjaan secara opsional. |
| [tahapan](tahapan.md) | - | Nama atau deskripsi tahapan pekerjaan. |
| [task_no](task_no.md) | - | Nomor atau kode identifikasi task yang unik per proyek, misalnya 'M1' atau '1.1'. |
