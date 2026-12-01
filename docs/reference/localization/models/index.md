# localization.models

Model data proyek, jadwal kerja, rencana pengadaan, kendala, permintaan BoD, dokumen terkait, MoM, dan laporan AI untuk aplikasi Localization.

## Definition

- **Type:** Module
- **Module:** Localization
- **Namespace:** `localization.models`

## Classes

| Class | Description |
| :--- | :--- |
| [BodComment](classes/BodComment/index.md) | A BoD comment on exactly one issue or one request (CHECK below). |
| [BodRequest](classes/BodRequest/index.md) | Model permintaan keputusan kepada BoD pada proyek Localization beserta status alur persetujuannya. |
| [Classification](classes/Classification/index.md) | A ship classification society, e.g. BKI or LR. |
| [DocumentComment](classes/DocumentComment/index.md) | Model komentar pengguna pada sebuah `RelatedDocument`. |
| [MoM](classes/MoM/index.md) | Model catatan rapat (`Minutes of Meeting`) pada aplikasi Localization. |
| [MoMAgenda](classes/MoMAgenda/index.md) | Model butir agenda tindak lanjut dalam sebuah `MoM` di Localization dengan format 5W+2H. |
| [Obstacle](classes/Obstacle/index.md) | Model kendala atau isu proyek pada aplikasi Localization. |
| [Pic](classes/Pic/index.md) | A team, division, or person without an account that can own an issue. |
| [Project](classes/Project/index.md) | Model proyek di aplikasi Localization termasuk atribut sinkronisasi IM4/ERP dan relasi klasifikasi kapal. |
| [ProjectAiReport](classes/ProjectAiReport/index.md) | Model penyimpanan hasil laporan analisis AI per proyek di aplikasi Localization. |
| [PurchasingPlan](classes/PurchasingPlan/index.md) | Model rencana pengadaan material proyek di aplikasi Localization. |
| [RelatedDocument](classes/RelatedDocument/index.md) | A project document: an uploaded file, or a link when there is no file. |
| [ShipType](classes/ShipType/index.md) | What a project builds or delivers, e.g. "Floating Dock" or "Software System". |
| [SupervisorReport](classes/SupervisorReport/index.md) | Model laporan ringkasan eksekutif AI lintas proyek untuk suatu rentang tanggal pada modul Localization. |
| [TaskPhase](classes/TaskPhase/index.md) | Pilihan `TextChoices` untuk lima fase utama jadwal kerja proyek di Localization. |
| [TaskRegister](classes/TaskRegister/index.md) | Model baris tugas atau milestone jadwal proyek di Localization beserta kolom sinkronisasi IM4/ERP. |
| [Yard](classes/Yard/index.md) | A yard or site where a project's work happens; one project may use several. |
