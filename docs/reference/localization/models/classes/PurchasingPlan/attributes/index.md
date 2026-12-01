# Attributes (PurchasingPlan)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [lead_time](lead_time.md) | - | Teks keterangan lead time pengadaan material. |
| [material](material.md) | - | Nama material yang direncanakan pengadaannya. |
| [procurement_start](procurement_start.md) | - | Tanggal dimulainya proses pengadaan. |
| [project](project.md) | - | FK opsional ke `Project` pemilik rencana pengadaan. |
| [seq](seq.md) | - | Nomor urut rencana pengadaan dalam proyek. |
| [sequence_used_target_date](sequence_used_target_date.md) | - | Tanggal target material dibutuhkan oleh tahapan pekerjaan. |
| [sequence_used_target_event](sequence_used_target_event.md) | - | Nama pekerjaan atau kejadian yang membutuhkan material tersebut. |
| [STARTING_STATUS](STARTING_STATUS.md) | - | Nilai status awal ('Not Started') yang ditetapkan view saat membuat rencana pengadaan baru. |
| [status](status.md) | - | Status teks bebas progres rencana pengadaan, misalnya 'In Progress' atau 'Preparing Tender'. |
