# TaskRegister

Model baris daftar pekerjaan atau milestone pada jadwal proyek.

## Definition

- **Type:** Class
- **Namespace:** `pinishi.models`
- **Bases:** `models.Model`

```python
class TaskRegister
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [actual_mulai](attributes/actual_mulai.md) | Tanggal aktual pekerjaan mulai dikerjakan. |
| [actual_selesai](attributes/actual_selesai.md) | Tanggal aktual pekerjaan selesai dikerjakan. |
| [durasi](attributes/durasi.md) | Properti yang menghitung selisih hari antara `mulai` dan `selesai`, atau None bila salah satunya kosong. |
| [is_milestone](attributes/is_milestone.md) | Penanda boolean apakah baris jadwal ini merupakan milestone kunci proyek. |
| [kuantitas](attributes/kuantitas.md) | Keterangan kuantitas atau volume pekerjaan secara opsional. |
| [mulai](attributes/mulai.md) | Tanggal rencana dimulainya pekerjaan. |
| [phase](attributes/phase.md) | Fase proyek pekerjaan berdasarkan pilihan `TaskPhase`. |
| [pic](attributes/pic.md) | Nama orang atau divisi penanggung jawab pekerjaan. |
| [project](attributes/project.md) | FK opsional ke `Project` pemilik baris task register ini. |
| [selesai](attributes/selesai.md) | Tanggal target selesainya pekerjaan secara opsional. |
| [tahapan](attributes/tahapan.md) | Nama atau deskripsi tahapan pekerjaan. |
| [task_no](attributes/task_no.md) | Nomor atau kode identifikasi task yang unik per proyek, misalnya 'M1' atau '1.1'. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Konfigurasi `Meta` yang mewajibkan keunikan pasangan `project` dan `task_no`. |
